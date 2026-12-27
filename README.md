# 樱之诗·天球浮世樱 | Sakura no Uta: Celestial Ukiyo

一款专为 **Antigravity** 桌面端打造的浅色日式浮世绘和纸自定义主题插件，灵感源自视觉小说《樱之诗（サクラノ詩）》中的少女 **「御樱禀」**（秋千读《快乐王子》×《天球的奇迹》× 10 周年版 ED 浮世绘和纸美学）。

以温润的**暖象牙宣纸和纸**为底、**古董鎏金云纹**与**天球金环**勾勒诗意、**绯红发带**点染核心交互、**广重靛蓝与暮樱紫**晕染天色，将千年樱下远望弓张山峦的秋千背影，以及无边框金燕和纸流烟融入日常对话与编码体验。

> 姊妹主题推荐：[樱之刻·翡翠画廊（本间心铃主题）](https://github.com/Misakuraring/sakura-no-toki-emerald-gallery)

---

## 视觉预览 / Previews

### Home 欢迎页 · 千年樱秋千与天球金燕
![Home Preview](previews/preview-home.webp)

### Chat 对话页 · 无框和纸金燕与丝绸流烟
![Chat Preview](previews/preview-chat.webp)

---

## 主题特色 / Features

- **暖象牙和纸浮世绘色板**：精准取色自 2K 和纸底画（`#FAF6EB`）并无缝过渡至温润浅米侧栏（`#F5F0E3`），搭配半透明和纸卡片与古董金细框，全部 **12 项核心对比度均通过 WCAG AA 护眼校验**。
- **日本岩彩 Prism 代码高亮**：专为暖色和纸调校的传统岩彩语法配色（禀之绯红关键字、广重天球蓝函数、古董金赭石字符串、若竹青数字、松烟灰褐注释），久看清透不刺眼。
- **双场景 2K 壁纸 + 自适应正文列宣纸护眼层**：
  - **Home 页**：2K 现代浮世绘和纸版画，呈现古董鎏金双线云纹角框、盛开千年樱、粉雾晨海与弓张远山电线塔、天球金环、古董金燕，以及高坐秋千、膝放小精装童话书的御樱禀微侧背影（专门适配 Antigravity Home 垂直渐隐曲线，关键远景与人物均落于清晰区）。
  - **Chat 页**：100% 无边框暖象牙和纸构图，左上探出盛开樱枝与古董金珠流苏，左下散落落樱与金色小燕羽，右下古董金箔小燕振翅带出零噪点樱粉 × 暮紫蓝 × 鎏金丝绸流烟温柔托住底部输入框。
  - **自适应阅读列护眼薄纱 (`chatColumn`)**：内置随窗口宽度自动贴合正文列的羽化和纸薄纱与动态微飘樱瓣（支持 `prefers-reduced-motion` 减弱动态），既让阅读列外侧的樱花树与金燕 100% 保持高清锐利，又将伸入顶部文字区的花枝线条温柔淡化为清雅水印，实测最深线条处文字对比度仍达 `7.57:1`（超 WCAG AAA 标准），彻底不挡字、不花眼。

### 核心色卡

| 用途 | 色值 | 意象说明 |
| :--- | :--- | :--- |
| 主背景 (`background`) | `#FAF6EB` | 暖象牙浮世绘和纸底色 |
| 侧边栏 (`sidebar`) | `#F5F0E3` | 浅米宣纸，与画布自然融为一体 |
| 卡片与输入框 (`card`) | `#FCF9F2DC` | 透光和纸笺卡片底色 |
| 边框细线 (`border` / `cardBorder`) | `#B8935233` / `#B8935259` | 古董鎏金双线微框 |
| 核心高亮 (`primary`) | `#A82D49` | 御樱禀长发绯红缎带 |
| 代码与链接 (`codeForeground` / `link`) | `#2C4B7A` / `#2B5085` | 广重天球靛青岩彩 |

---

## 安装方法 / Installation

将本仓库放到 Antigravity 本地插件目录中即可直接生效，无需任何编译或额外依赖。

### 方式一：使用 Git 克隆（推荐，方便后续更新）

- **Windows (PowerShell)**：
  ```powershell
  git clone https://github.com/Misakuraring/sakura-no-uta-celestial-ukiyo.git "$env:USERPROFILE\.gemini\config\plugins\sakura-no-uta-celestial-ukiyo"
  ```

- **macOS / Linux**：
  ```bash
  git clone https://github.com/Misakuraring/sakura-no-uta-celestial-ukiyo.git ~/.gemini/config/plugins/sakura-no-uta-celestial-ukiyo
  ```

### 方式二：手动下载 ZIP

1. 点击本仓库右上角 **Code → Download ZIP** 并解压；
2. 将解压后的文件夹重命名为 `sakura-no-uta-celestial-ukiyo`（确保目录内直接包含 `plugin.json`、`themes/` 和 `assets/`）；
3. 移动到对应系统的插件目录：
   - **Windows**：`C:\Users\<你的用户名>\.gemini\config\plugins\sakura-no-uta-celestial-ukiyo\`
   - **macOS / Linux**：`~/.gemini/config/plugins/sakura-no-uta-celestial-ukiyo/`

### 启用主题

1. 重新打开或刷新 **Antigravity** 桌面端；
2. 前往 **Settings（设置）→ Appearance（外观）→ Preset（预设）**；
3. 选择 **樱之诗·天球浮世樱** 即可应用。

---

## 兼容性提示 / Compatibility Notes

- 本主题与姊妹主题 [樱之刻·翡翠画廊](https://github.com/Misakuraring/sakura-no-toki-emerald-gallery) 完全独立，可同时安装并在 **Settings → Appearance → Preset** 中一键自由切换。
- 如果您同时安装了 **`agy-beautify`** 等外观增强插件，请在其模块设置中关闭 **「外观美化 / 液态玻璃」** 等主题色覆盖项，以免覆盖本主题的和纸配色与侧栏融合效果（其余如监控台、自动压缩、中文汉化、主题字体等模块可正常保留）。
- 更新壁纸后若遇到桌面端图片缓存未刷新，可在 **Settings → Appearance → Preset** 中先切换一次 `Default`，再切回 **樱之诗·天球浮世樱**。

---

## 版权与免责声明 / Disclaimer & License

- 本项目为基于游戏《樱之诗（サクラノ詩）》（枕 / Makura）角色与意象创作的**非商业同人粉丝主题插件**，与官方没有任何隶属或商业合作关系。
- 仓库中的壁纸图像素材为 AI 辅助生成并经人工二次精修合成，**仅供个人学习交流与桌面美化使用，严禁用于任何商业用途或二次售卖**。
- 本项目的主题 JSON 配色配置与 SVG 矢量脚本遵循 [MIT License](LICENSE) 开源。
