# houda-leads-skill

Claude Code skill：厚達端子台潛在客戶名單的整套流程（[houda-leads](https://github.com/MarcusTseng0101/houda-leads) 這個 CLI 的操作手冊）。

細分表轉 CSV → 只用快取重算 → 四國合併出兩份表（我們的格式、學長的統一格式）→ 台灣登記異動 → 定期重抓。

## 安裝

```bash
git clone https://github.com/MarcusTseng0101/houda-leads-skill.git
mkdir -p ~/.claude/skills/houda-leads
cp houda-leads-skill/skills/houda-leads/SKILL.md ~/.claude/skills/houda-leads/
```

裝好後在 Claude Code 說「跑名單」「厚達給了新細分表」「出學長的表」就會用到。

這個 repo 只有 skill，不含任何名單、厚達的產品表或範本。
