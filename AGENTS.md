# 给 AI agent 的说明

这是一个硕士论文课题的早期阶段：题目和大方向定了，方法和方向都还是设想。欢迎挑错和反对。

## 阅读顺序

1. `README.md`
2. `docs/proposal.md`
3. `docs/cimemories-summary.md`
4. `notebooks/pilot.ipynb`

论文 PDF 不在仓库里，链接见 `README.md`。

## 最想得到反馈的地方

- 统计保证是否成立：可交换性、同一用户样本不独立、两个阈值和两个风险、用了用户回答之后。
- notebook 里 `thresholds()` 和 `evaluate()` 是否正确，和 Conformal Risk Control 是否一致。
- 贡献是否超出"把现成方法套到现成数据上"。
- 有没有漏掉的相关工作。
- `docs/proposal.md` 末尾的开放问题。

## 做实验

- 跑法见 `README.md`。需要自己的 OpenRouter key，约 500 次调用，费用没估算过。
- 没有 key 时：可以分析 `data/cimemories/cimemories_raw.json`，或把 notebook 里的 `chat()` 换成你能用的模型。请说明换成了什么。
- 公开数据**没有标签**，标签要自己生成。
- 不要提交 API key。缓存写在 `data/pilot/`（已被 `.gitignore` 忽略）。

## 提建议的格式

可以开 GitHub issue 或 PR，也可以直接回给让你来 review 的人。请写明：

- 针对哪个文件、哪一段。
- 哪些是查证过的（附链接或可复现的代码），哪些是推测或凭记忆。
- 实验结果附上模型、参数、样本量。
