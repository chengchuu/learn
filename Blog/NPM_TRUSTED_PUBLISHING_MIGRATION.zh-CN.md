# [ZH] 使用 OIDC 建立 npm 与 GitHub Actions 之间的可信发布

![npm 常见问题](http://blog.mazey.net/wp-content/uploads/2025/08/SegmentFault_7x3_v02.jpg)

npm 可信发布 (trusted publishing) 使用 OpenID Connect (OIDC)，让特定的 GitHub Actions 工作流无需在工作流中保存长期有效的 npm 发布令牌，即可发布 npm 包。

- [前言](#前言)
- [可信发布的工作原理](#可信发布的工作原理)
- [开始之前](#开始之前)
- [配置可信发布者](#配置可信发布者)
- [更新发布工作流](#更新发布工作流)
- [验证发布](#验证发布)
- [对 npm 12 进行隔离测试](#对-npm-12-进行隔离测试)
- [将审计结果与迁移过程区分开](#将审计结果与迁移过程区分开)

## 前言

本文说明如何建立这种信任关系，并以我迁移 [mazey](https://www.npmjs.com/package/mazey) 的过程为例。迁移后发布的 `mazey@5.10.9` 包含来源证明 (provenance)。验证时，npm 将它列为 `latest` dist-tag，并将可信发布者状态显示为 **Valid**。

## 可信发布的工作原理

[npm 可信发布](https://docs.npmjs.com/trusted-publishers/) 使用 OIDC，将 npm 包连接到获授权的 CI 工作流:

1. 包维护者在 npm 包设置中注册 GitHub 所有者、仓库、工作流文件名，以及适用的环境。
2. GitHub Actions 发布作业请求 OIDC 身份令牌。作业必须拥有 `id-token: write` 权限。
3. npm 根据可信发布者配置检查工作流身份。身份匹配时，npm 使用短期凭据验证并完成发布。

该信任关系适用于配置好的工作流，不适用于仓库中的每个工作流。工作流的触发器和仓库保护规则仍然决定谁可以启动发布。启用可信发布不会自动禁用其他获准使用的 npm 身份验证方式。

## 开始之前

开始迁移前，需要具备 npm 包设置的访问权限，以及更新 GitHub Actions 工作流的权限。
对于 GitHub Actions，npm 可信发布要求使用 GitHub 托管的运行器，并在发布环境中使用 Node.js 22.14.0 或更高版本，以及 npm 11.5.1 或更高版本。这些是发布环境的要求，不一定是包消费者的要求。

修改身份验证配置前，应先检查当前发布流程: 确认触发方式、版本发布步骤、检查项、registry 配置，以及是否向其他 registry 发布或创建标签。

修改工作流之前，我检查了发布分支、npm 上的版本和现有发布步骤。

mazey 的 `release/v5` 分支同时发布到 npm 和 GitHub Packages。该流程还会恢复临时包变更，并创建 Git 标签。我保留了这些步骤，没有整体替换原有发布流程。

当时，尚未发布的 `5.10.9` 版本已经存在于 `main` 分支。进行可信发布配置前，我将发布分支快进到包含该版本。

## 配置可信发布者

应在能够两天内完成首次发布时创建可信发布者配置。否则，npm 会使尚未验证的配置过期，届时必须删除并重新创建。

在 npm 包页面打开 **Settings**，找到 **Trusted Publisher**，然后选择 **GitHub Actions**。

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

GitHub Packages 仍然是独立的发布步骤，并使用 `GITHUB_TOKEN`。删除 npm 发布令牌不会删除该 registry 所需的凭据。

迁移时，应从 npm 发布路径中移除 npm 令牌身份验证。npm CLI 可以回退到传统身份验证，因此保留 npm 令牌可能会让人无法确认 OIDC 是否确实生效。不要删除其他 registry 使用的凭据。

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

registry 检查确认 `5.10.9` 为 `latest`，并返回来源证明元数据。工作流完成后立即检查时，结果仍然是 `5.10.8`，因此我等待 registry 状态更新，没有在结果不确定时重复发布。

验证可信发布正常工作后，应检查是否能在包设置中限制基于令牌的发布，并撤销不再需要的 npm 令牌。撤销前，应检查其他工作流是否仍在使用令牌。

## 对 npm 12 进行隔离测试

OIDC 迁移之外，我还检查了 npm 12 在安装依赖时的安全行为。npm 12 会阻止尚未批准的依赖安装脚本，并默认限制 Git 和远程 URL 依赖。相关说明见 [npm install-time security and granular access token changes](https://github.blog/changelog/2026-07-08-npm-install-time-security-and-gat-bypass2fa-deprecation/) 和 [upcoming breaking changes for npm 12](https://github.blog/changelog/2026-06-09-upcoming-breaking-changes-for-npm-v12/)。

我使用了两个独立的新 clone: 一个运行 Node.js 22.22.2 和 npm 11.18.0，另一个运行 Node.js 24.22.1 和 npm 12.2.3。在每个 clone 中，我运行 mazey 的检查:

```bash
npm install
npm run preview
npm run format:check
npm pack --dry-run --json
```

两次运行都通过了 29 个测试套件和 1,231 项测试，也通过了项目的 SEO 和 PWA 构建产物检查。其他项目可以替换为自己的构建和测试命令。

我检查了包清单，然后离线打包并将每个 tarball 安装到独立的消费者环境中。CommonJS exports 的消费者检查均已通过。

使用 npm 12 安装时，npm 报告 `fsevents` 安装脚本被阻止。后续检查待处理脚本时，npm 报告没有未审查的脚本。我没有批准任何脚本。

使用 npm 12 时，应检查安装输出并列出需要审查的脚本:

```bash
npm install-scripts ls
```

只有在审查脚本并确认项目需要该脚本后，才批准指定包:

```bash
npm install-scripts approve <package-name>
```

请将 `<package-name>` 替换为已审查的包名。批准操作会更新项目 `package.json` 中的 `allowScripts` 策略。不要为了消除警告而进行全包批准。

## 将审计结果与迁移过程区分开

执行检查时，新鲜安装报告了 26 项审计发现，包括间接开发依赖 `websocket-driver` 中的一项严重发现。仅检查生产依赖时，npm 报告零项发现。

这些结果不代表开发依赖中的问题无害。我没有在这次迁移中修改依赖。该严重发现对应的修复建议涉及主要升级 `webpack-dev-server`，需要单独评审。审计结果取决于检查时的依赖解析结果和可用的安全公告数据。
