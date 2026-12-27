# fanqie-batch-publish

把本地 Markdown 章节批量发布到番茄小说作家后台的工具，基于 Playwright 驱动浏览器操作后台页面。

基于开源项目 [amm10090/fanqie-publisher-skill](https://github.com/amm10090/fanqie-publisher-skill)（MIT）改造，2026-12-27 实测一次性批量发布 127 章存稿跑通，提速后约 10–15 秒/章。

## 功能

- 一章一个 Markdown 文件，自动解析章节号、标题、正文，逐章填入后台并发布
- 发布前回读正文逐字比对，不一致中止该章，避免乱码/截断
- 自动处理拦路弹窗：错别字纠错、内容检测方式（选「仅基础检测」）、分卷引导、「我知道了」等
- AI 申报可配置（`--ai-declare yes|no`，默认 `yes` 如实申报）
- 本地记录已发布章节，防重复发布；失败停在失败章，不跳章，重跑从失败章续发
- 支持立即发布与定时发布、指定分卷、从某章开始、限制章数
- 可作为 AI Agent 的 skill 使用（见 `SKILL.md`），也可直接命令行运行

## 适用场景

- **半连载/完本模式签约前批量发存稿**：签约前每日/每月提交字数不限，适合把几十到上百章存稿一次发完冲签约字数线
- 连载模式日常更新：可用 `--daily-limit-chars` 设置每日字数守卫（见注意事项的额度规则）
- 不适合：没有存稿文件、需要边写边发的场景；本工具不负责写作和建书

## 安装

需要 Node.js、Python 3 和 Chromium/Chrome。

```bash
git clone <本仓库地址>
cd fanqie-batch-publish
npm install
npx playwright install chromium
```

Windows 用户注意：Python 安装时勾选 "Add to PATH"；终端建议先执行 `chcp 65001` 切到 UTF-8，避免中文乱码。

## 用法

### 1. 准备章节文件

一章一个 `.md` 文件，UTF-8 无 BOM，文件名建议补零排序，内容第一行是一级标题：

```markdown
# 第001章 启程

正文第一段……

正文第二段……
```

预览解析结果（不操作后台）：

```bash
python3 scripts/prepare_chapters.py --dir /path/to/chapters --preview
```

### 2. 配置作品

作品 ID 在作家后台作品页 URL 里能看到。两种配置方式：

```bash
# 方式一：命令行参数
node scripts/publish_fanqie.js --book-id <作品ID> --book-name <书名> ...

# 方式二：环境变量
export FANQIE_BOOK_ID=<作品ID>
export FANQIE_BOOK_NAME=<书名>
```

### 3. 登录

脚本通过 CDP 连接一个独立配置的 Chrome（与日常浏览器登录态不共享）。先启动带调试端口的 Chrome：

```bash
# Windows 示例（路径按本机调整，user-data-dir 用独立目录）
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%CD%\chrome-profile" https://fanqienovel.com/main/writer/
```

再运行登录脚本，按提示用番茄小说/番茄作家助手扫码：

```bash
node scripts/login_fanqie.js --cdp http://127.0.0.1:9222
```

登录态保存在本地 `state/` 目录（已在 `.gitignore` 中，不要提交到仓库）。

### 4. 先单章测试

```bash
# 只填编辑器不发布，人工核对
node scripts/publish_fanqie.js --cdp http://127.0.0.1:9222 \
  --book-id <作品ID> --book-name <书名> \
  --file /path/to/chapters/第001章_启程.md --mode immediate --fill-only

# 推进到最终发布弹窗但不提交，核对分卷/AI申报选项
node scripts/publish_fanqie.js --cdp http://127.0.0.1:9222 \
  --book-id <作品ID> --book-name <书名> \
  --file /path/to/chapters/第001章_启程.md --mode immediate --to-final-modal
```

### 5. 批量发布

```bash
node scripts/publish_fanqie.js --cdp http://127.0.0.1:9222 \
  --book-id <作品ID> --book-name <书名> \
  --dir /path/to/chapters --mode immediate --confirm-publish
```

常用参数：

| 参数 | 说明 |
|---|---|
| `--book-id` / `--book-name` | 作品 ID / 书名（或环境变量 `FANQIE_BOOK_ID` / `FANQIE_BOOK_NAME`） |
| `--dir` / `--file` | 章节目录 / 单章文件 |
| `--start-from <关键词>` | 从标题含关键词的章节开始 |
| `--limit <n>` | 本次最多发 n 章 |
| `--mode immediate\|scheduled` | 立即发布 / 定时发布（配合 `--schedule-at`） |
| `--ai-declare yes\|no` | 「是否使用 AI」申报，默认 `yes` |
| `--daily-limit-chars <n>` | 每日字数守卫，默认 0 = 不限 |
| `--volume <分卷名>` | 指定分卷 |
| `--screenshots` | 开启每章截图（调试用，默认关以提速） |
| `--fill-only` / `--to-final-modal` | 只填稿 / 停在最终弹窗，不提交 |
| `--confirm-publish` | 真正提交发布（不加则不提交） |

## 注意事项

- **防重复**：发布前先在后台确认已发到第几章，待发目录只放未发章节；已发文件移出目录或改名。脚本有本地发布记录，但不要只依赖它。
- **发布期间不要动键鼠、不要关浏览器**，避免干扰自动化操作。
- **Chrome 独立配置**：脚本浏览器与日常 Edge/Chrome 登录态不共享，登录失效时必须在脚本的 Chrome 里扫码。
- **字数额度**（2026-10-20 起长篇发文规则第二版，以后台实时提示为准）：半连载/完本签约前提交字数不限；签约后 Lv.0–Lv.1 单本每天少于 2 万字、每月少于 40 万字，Lv.2–Lv.3 每天少于 3 万字，Lv.4 及以上每天少于 5 万字。连载模式请用 `--daily-limit-chars` 自行守卫。
- **AI 申报合规**：内容由 AI 生成或辅助生成的，必须如实申报（`--ai-declare yes`，也是默认值）。不要用本工具虚假申报。
- **签约机会有限**：半连载签约共 3 次申请机会，等全部章节过审、字数达标后再申请，不要用脚本自动申请。
- 平台页面结构会变，弹窗识别可能失效；失败时脚本会停在失败章并报错，修好后重跑即可续发。

## 相对原版的改进

- 登录检测误判修复：已登录页面含隐藏登录文案时，原版误判「二维码过期」等扫码超时；改为先看后台正向信号（章节管理/新建章节等）再判定
- 内容检测方式弹窗按文本「仅基础检测」识别，不依赖会变的 class
- 拦截器加固：轮次 10 → 25、点击加超时兜底（防崩进程）、空文本弹窗等待而非直接报错
- 提速：默认关每章截图（`--screenshots` 可开），实测约 10–15 秒/章
- 每日字数守卫默认不限（适配半连载签约前），可参数开启
- 作品 ID/书名参数化（`--book-id`/`--book-name`/环境变量），不再写死在源码
- AI 申报可配置且默认如实申报
- 进程显式退出，避免发完不退出锁住日志文件
- Windows 下 Python 命令与 UTF-8 编码适配

## 免责声明

本工具通过自动化操作作家后台页面发布章节，属于非官方方式，可能违反平台服务条款，存在账号限流、功能限制甚至封号风险。使用前请阅读并遵守番茄小说平台规则，后果自负。作者不对因使用本工具造成的任何损失负责。建议先单章测试、控制发布节奏，不要用于刷量、灌水或发布违规内容。

## License

MIT。基于 [amm10090/fanqie-publisher-skill](https://github.com/amm10090/fanqie-publisher-skill) 改造，保留原作者署名，见 `LICENSE`。
