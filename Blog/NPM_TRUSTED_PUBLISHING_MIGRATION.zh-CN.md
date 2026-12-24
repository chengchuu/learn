# [ZH] 使用 OIDC 建立 npm 与 GitHub Actions 之间的可信发布

![npm 常见问题](http://blog.mazey.net/wp-content/uploads/2025/08/SegmentFault_7x3_v02.jpg)

npm 可信发布 (trusted publishing) 使用 OpenID Connect (OIDC)，让特定的 GitHub Actions 工作流无需在工作流中保存长期有效的 npm 发布令牌，即可发布 npm 包。

- [前言](#前言)
- [可信发布的工作原理](#可信发布的工作原理)
- [开始之前](#开始之前)
- [配置可信发布者](#配置可信发布者)
- [更新发布工作流](#更新发布工作流)
- [验证发布](#验证发布)

## 前言

本文以 [mazey](https://www.npmjs.com/package/mazey) 的迁移为例，介绍 npm 可信发布的配置和验证流程。

## 可信发布的工作原理

[npm 可信发布](https://docs.npmjs.com/trusted-publishers/) 使用 OIDC，将 npm 包连接到获授权的 CI 工作流:

1. 包维护者在 npm 包设置中注册 GitHub 所有者、仓库、工作流文件名，以及适用的环境。
2. GitHub Actions 发布作业请求 OIDC 身份令牌。作业必须拥有 `id-token: write` 权限。
3. npm 根据可信发布者配置检查工作流身份。身份匹配时，npm 使用短期凭据验证并完成发布。

该信任关系适用于配置好的工作流，不适用于仓库中的每个工作流。工作流的触发器和仓库保护规则仍然决定谁可以启动发布。启用可信发布不会自动禁用其他获准使用的 npm 身份验证方式。

## 开始之前

开始迁移前，需要有权限访问 npm 包设置并修改 GitHub Actions 工作流。GitHub Actions 发布需要使用 GitHub 托管的运行器、Node.js 22.14.0 或更高版本和 npm 11.5.1 或更高版本。这些要求针对发布环境，不一定适用于包消费者。

修改身份验证前，先确认当前发布流程的触发方式、版本步骤、检查项和 registry 配置，并检查是否还要发布到其他 registry 或创建 Git 标签。

## 配置可信发布者

在 npm 包页面打开 **Settings**，找到 **Trusted Publisher**，然后选择 **GitHub Actions**。

应在能够两天内完成首次发布时创建可信发布者配置。否则，npm 会使尚未验证的配置过期，届时必须删除并重新创建。

![mazey 包设置页面中，GitHub Actions 作为可信发布者的选项。](images/npm-trusted-publishing-assets/01-select-github-actions-annotated.jpg)

输入自己的工作流信息。对于 mazey，我输入了以下信息:

- **Organization or user:** `chengchuu`
- **Repository:** `mazey`
- **Workflow filename:** `publish-npm.yml`
- **Environment name:** 空白
- **Allow npm publish:** 已启用

只输入工作流文件名，不要输入完整路径 `.github/workflows/publish-npm.yml`。如果发布作业未使用 GitHub Actions environment，应该将环境名称留空，就像 mazey 的工作流一样。如果使用了 environment，应输入匹配的环境名称。

![chengchuu/mazey 的 GitHub Actions 可信发布者表单，direct npm publishing 已启用。](images/npm-trusted-publishing-assets/02-configure-publisher-annotated.jpg)

我启用了 direct publishing，以保留 mazey 的现有发布流程。也可以启用 staged publishing，让维护者先检查并批准待发布版本，再执行发布。

保存配置后，npm 显示 **Pending validation**。下图是在首次发布前拍摄的，该状态不能证明发布已经正常工作。

![首次发布前，mazey 可信发布者显示 Pending validation。](images/npm-trusted-publishing-assets/03-pending-validation.jpg)

## 更新发布工作流

发布作业需要申请 OIDC 令牌的权限。我在作业级别添加了 `id-token: write`，并保留 GitHub Packages 和 Git 标签所需的权限:

```yaml
permissions:
  contents: write
  packages: write
  id-token: write
```

该工作流运行在 GitHub 托管的运行器上，使用 Node.js 22，并在测试作业和发布作业中安装 npm 11.18.0:

```yaml
- name: Set up npm
  run: npm install --global npm@11.18.0
```

发布作业通过 `actions/setup-node@v7` 配置 `https://registry.npmjs.org/`。随后，我从 npm 发布步骤中删除了 `NODE_AUTH_TOKEN`:

```yaml
- name: Publish to npm
  run: npm publish --access public
```

以上片段不是完整工作流的替代品。请保留项目所需的触发器、检查项、权限和其他发布步骤。设置作业级权限时，应保留该作业需要的其他权限。

GitHub Packages 仍通过独立步骤使用 `GITHUB_TOKEN`，不要删除其他 registry 所需的凭据。

npm CLI 可能回退到传统身份验证，因此应确认 npm 发布路径中没有其他可用的 npm 令牌，以判断 OIDC 是否生效。验证成功后，可考虑在包设置中限制基于令牌的发布，并撤销不再需要的 npm 令牌。撤销前，检查其他工作流是否仍在使用这些令牌。

## 验证发布

运行配置好的工作流，并检查发布日志。然后，在 npm registry 中验证已发布版本、dist-tag 和来源证明。成功执行的 CI 步骤或显示 **Valid** 的可信发布者状态不能替代对 registry 的检查。

对于 mazey，我使用以下命令:

```bash
npm view mazey@5.10.9 version
npm view mazey dist-tags --json
npm view mazey@5.10.9 dist.attestations --json
```

请将 `mazey` 和 `5.10.9` 替换为自己的包名和发布版本。

[mazey 发布运行](https://github.com/chengchuu/mazey/actions/runs/51497677950) 已成功完成。
其 npm 发布日志显示 `+ mazey@5.10.9` 和已签名的来源证明，并在 [透明日志](https://search.sigstore.dev/?logIndex=4573682337) 中产生记录。GitHub Packages 发布、清理、`v5.10.9` 标签和 Pages 工作流也已成功完成。

发布完成后，npm 将可信发布者状态显示为 **Valid**。包页面也显示版本为 `5.10.9`。

![版本为 5.10.9 的 mazey 包，可信发布者状态为 Valid。](images/npm-trusted-publishing-assets/04-valid-publisher.jpg)

registry 检查确认 `5.10.9` 为 `latest`，并返回来源证明元数据。
