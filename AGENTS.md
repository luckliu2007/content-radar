# AGENTS.md

给 AI 编程智能体（以及人类贡献者）的项目说明：在本仓库动手之前先读这一页。格式遵循 [AGENTS.md](https://agents.md/) 约定；与 [CONTRIBUTING.md](CONTRIBUTING.md) 冲突时以 CONTRIBUTING.md 为准。

## 项目是什么

每日内容雷达：一个只用 Python 标准库的脚本（`radar.py`）和一个可复用工作流（`.github/workflows/radar.yml`）。各学习资源仓库通过 `uses: luckliu2007/content-radar/.github/workflows/radar.yml@main` 调用，每天检查已收录 GitHub 项目的健康度、发现新候选，并以 `content-radar` Issue 发布。

## 改动前要知道

- 调用方都跟随 `@main`：**合并到 main 的改动会在下一次定时运行时同时作用于所有仓库**。改动要小，先在本地对至少一个调用仓库跑通。
- 只用标准库，不引入第三方依赖。
- `--apply-renames` 只自动修复**同一 owner 下的改名**；转移到其他 owner 的项目一律只报告，由人工核实后写进调用仓库 `radar.json` 的 `verified_transfers`（防止被仓库劫持带到恶意地址）。
- 冒充商业软件下载、破解版的诱饵仓库由 `looks_like_lure()` 过滤，报告里只写数量、不列链接。新增规则时同时用正常项目名测试，避免误判。

## 本地检查

```bash
python -m py_compile radar.py
# 对一个调用仓库试跑（不加 --apply-renames，不会改文件）；需要已登录的 gh 或 GITHUB_TOKEN
python radar.py --root ../English-study --config ../English-study/.github/radar.json --out /tmp/radar
```

## 写作约定

- 代码注释、报告文案和 README 用简体中文。
- README 的配置示例、字段说明要和 `radar.py` 实际行为一致；改了行为就同步改 README。

## 提交与 Pull Request

- 一个 PR 只做一件事；标题和描述用中文，写清改动原因、对调用仓库的影响，以及本地试跑结果。
- 改了过滤或判断规则的，在描述里列出用来测试的正例和反例。

## 不要做

- 不要修改仓库设置（Pages、About 简介、主题标签、主页地址等由维护者处理）。
- 不要强推（force push）或改写已合并的历史。
- 不要提交任何凭据、API Key 或个人信息。
