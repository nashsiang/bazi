# 贡献指南 | Contributing Guide

感谢你对 **bazi** 项目的关注！无论是发现排盘误差、提出新功能点子，还是直接优化代码，都非常欢迎你的参与。  
Thank you for your interest in **bazi**! Whether you spot a charting discrepancy, have a feature idea, or want to improve the code, your contributions are welcome.

---

## 🐛 反馈 Bug 或排盘误差 | Reporting Bugs & Discrepancies

如果你发现排盘结果、节气分月、干支交互或十神评分有误，请通过 [Issues](https://github.com/nashsiang/bazi/issues) 提交，并尽量包含以下信息：  
If you notice an issue with the chart, solar terms, interactions, or scoring, please open an [Issue](https://github.com/nashsiang/bazi/issues) and include:

* **测试生辰信息 (Birth Date & Time)**：公历日期、时间与时区（可使用示例日期，请勿公开他人隐私）。
* **当前结果 (Actual Result)**：页面目前显示的排盘或评分结果。
* **预期结果 (Expected Result)**：你认为正确的结果及参考依据（例如特定流派或万年历）。
* **设备/浏览器 (Environment)**：如 Chrome / Safari、桌面端或手机端（若为排版问题，欢迎附截图）。

---

## 💡 功能建议与交流 | Feature Requests & Ideas

如果你有关于新功能、界面优化或命理规则的想法，欢迎先到 [Discussions](https://github.com/nashsiang/bazi/discussions) 发帖讨论。  
For new features, UI improvements, or metaphysics rule discussions, feel free to start a topic in [Discussions](https://github.com/nashsiang/bazi/discussions).

---

## 🛠️ 提交代码 | Submitting Pull Requests

1. **Fork** 本仓库到你的账号。
2. 创建新分支（例如：`git checkout -b fix/solar-term-edge`）。
3. 完成修改后在本地浏览器打开 HTML 文件测试，确保排盘与界面正常。
4. 提交修改并推送到你的分支，然后发起 **Pull Request (PR)**，简要说明改动内容与原因。

---

## 📌 项目约定 | Project Guidelines

* **保持纯前端零依赖 (Zero Dependencies)**：本项目采用纯 HTML / JavaScript 构建，请在提交修改时尽量避免引入庞大的外部框架或构建工具。
* **代码清晰 (Keep it clean)**：修改计算逻辑（尤其是 24 节气、十神权重、干支合冲规则）时，请在 PR 说明中附带简单的测试对比。
* **友善交流 (Be respectful)**：参与讨论与协作请遵守项目的 [Code of Conduct](CODE_OF_CONDUCT.md)。

---

*再次感谢你的支持与贡献！ / Thanks again for helping make this project better!*
