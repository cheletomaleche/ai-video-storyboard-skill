# ai-video-storyboard

AI 影片分鏡與 prompt 技能（Agent Skill）：做 AI 影片、短片、動畫前先分鏡——
鏡頭語言、節奏、人物鎖定、六段式 prompt、多段拼接（單段 10 秒上限）、
抽幀驗證。

## 使用方式

把 `SKILL.md` 放進你的 agent 技能目錄（例如 Muse 的 custom skills、
Claude Code 的 `.claude/skills/ai-video-storyboard/`），或直接把內容貼給
你的 AI 助手並請它照做。

## 內容重點

- 先確認人物與分鏡，再生成；風格定樣確認門
- 景別／角度／運鏡的意圖、180 度規則、節奏先在紙上定
- 六段式 prompt 模板：人物逐字複用、帶時間軸節拍、限制清單
- 長片拆段：snapshot 接續生成＋ffmpeg 拼接
- 抽幀驗證：段交界與關鍵節拍查換臉／服裝跳變／場景斷裂
- 誠實線：人物一致性是紀律＋機率，不承諾鎖臉；音訊與口型需人工終驗

## 致謝

整合改寫自以下 MIT 授權專案，概念歸原作者，文字為重新撰寫並精簡：

- [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills)（storyboard-artist、ai-video-prompts）
- [LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill)
- [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill)

## License

MIT
