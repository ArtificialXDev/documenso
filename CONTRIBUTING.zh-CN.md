# 为 Documenso 做贡献

[English](./CONTRIBUTING.md) | 简体中文

> **我们已不再接受外部拉取请求。**
>
> 除了一小群我们直接联系的受信任贡献者之外，我们不再合并外部 PR。新的拉取请求通常会被关闭，并建议改为提交 issue。这是一项安全决策，而不是对你工作的评判。请阅读 [Why We're Pausing External Pull Requests](https://documenso.com/blog/why-we-re-pausing-external-pull-requests) 了解完整原因。
>
> Documenso 仍然是开源的。你仍然可以阅读、审计、运行和复刻代码。最好的贡献方式是通过详细的 issue。

## 现在如何贡献

最有用的贡献是一份详细的 issue。请把它当作一份规格说明，细节越多越好：

- 你试图解决的问题，以及它影响到谁
- 你期望该功能或改动如何表现
- 边界情况、约束条件，以及任何你已经考虑过的事项
- 在需要时提供示例、模型图或参考资料

在创建 issue 之前，请先在 [existing issues](https://github.com/documenso/documenso/issues) 和 [discussions](https://github.com/documenso/documenso/discussions) 中搜索相关条目。如果提案足够详细并且符合 Documenso 的发展方向，我们会接手并基于它进行构建。

对于安全漏洞，请不要公开提交 issue。请改为遵循我们的 [Security Policy](./SECURITY.md)。

---

以下章节面向直接与我们共事的受信任贡献者，以及任何在本地运行 Documenso 或维护复刻的人。

## 仅使用英文的 PR 和 Issue

请用英文撰写所有 issue、拉取请求及相关评论，以便维护者和更广泛的贡献者社区能够跟上讨论。

## 认领 issue

在认领一个 issue 之前，请确保：

- 该 issue 已被打上 public 标签
- 该 issue 定义清晰且已被理解
- 尚无人被指派到该 issue
- 尚无人表达过处理它的意向

然后你可以：

1. 在该 issue 下评论，表达你要处理它的意向
2. 开始处理该 issue

随时欢迎在 issue 中提问或寻求澄清。

## 开发

开发分支是 <code>main</code>。所有拉取请求都应针对该分支。如果你需要入门帮助，[join us on Discord](https://documen.so/discord)。

1. 将本仓库 [Fork](https://help.github.com/articles/fork-a-repo/) 到你自己的
   GitHub 账号，然后
   [clone](https://help.github.com/articles/cloning-a-repository/) 到你的本地设备。
2. 创建一个新分支：

- 创建一个新分支（包含 issue id 和一段可读的描述）：

  ```sh
  git checkout -b feat/doc-999-somefeature-that-rocks
  ```

3. 查看 [Developer Setup](https://github.com/documenso/documenso/blob/main/README.md#developer-setup) 了解更多设置细节。

## 构建

> **注意**
> 请确保在推送代码或创建 PR 之前，你能够完成一次完整的生产构建。

你可以使用以下命令构建项目：

```bash
npm run build
```

## 使用 OpenCode 进行 AI 辅助开发

我们使用 [OpenCode](https://opencode.ai) 进行 AI 辅助开发。OpenCode 提供自定义命令和技能，帮助保持一致并简化常见工作流。

OpenCode 可与大多数主流 AI 提供商（Anthropic、OpenAI、Google 等）配合使用，也可以使用 [Zen](https://opencode.ai/zen) 获取经过优化的编码模型。请在 OpenCode 设置中配置你偏好的提供商。

> **重要**：所有由 AI 生成的代码在提交 PR 之前都必须由贡献者彻底审查。你有责任理解并验证你提交的每一行代码。如果我们发现贡献者只是把 AI 生成的代码原样扔过来而不做审查，他们将被禁止参与该仓库。

### 入门

1. 安装 OpenCode（其他安装方式见 [opencode.ai](https://opencode.ai)）：
   ```bash
   curl -fsSL https://opencode.ai/install | bash
   ```
2. 配置你的 AI 提供商（或使用 Zen 获取经过优化的模型）
3. 在项目根目录运行 `opencode`

### 可用命令

在 OpenCode 中输入命令名称即可使用这些命令：

| 命令                           | 描述                                                      |
| ------------------------------ | --------------------------------------------------------- |
| `/implement <spec-path>`       | 自主实现 `.agents/plans/` 中的一份规格                    |
| `/continue <spec-path>`        | 继续上一次会话中尚未完成的规格实现                        |
| `/interview <file-path>`       | 深入访谈，以完善一份规格或设计                            |
| `/document <module-path>`      | 为某个模块或功能生成 MDX 文档                             |
| `/commit`                      | 为已暂存的改动创建符合约定式提交规范的提交                |
| `/create-plan <slug>`          | 在 `.agents/plans/` 中创建新的计划文件                    |
| `/create-scratch <slug>`       | 在 `.agents/scratches/` 中创建用于记录的草稿文件          |
| `/create-justification <slug>` | 在 `.agents/justifications/` 中创建理由说明文件            |

### 典型工作流

1. **创建计划**：使用 `/create-plan my-feature` 为一个新功能起草规格
2. **完善规格**：使用 `/interview .agents/plans/<file>.md` 细化需求
3. **实现**：使用 `/implement .agents/plans/<file>.md` 构建该功能
4. **如有需要则继续**：使用 `/continue .agents/plans/<file>.md` 从上次中断的地方继续
5. **提交**：使用 `/commit` 创建符合约定式提交规范的提交

### Agent 文件

`.agents/` 目录存放 AI 生成的文件：

- **`.agents/plans/`** - 功能规格与实现计划
- **`.agents/scratches/`** - 临时笔记与探索
- **`.agents/justifications/`** - 决策依据与技术论证

这些文件使用唯一的 ID 格式（`{word}-{word}-{word}-{slug}.md`）以避免冲突。
