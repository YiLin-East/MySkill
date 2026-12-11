---
name: admob-appeal-text-vault
description: 根据 AdMob 政策通知截图或文字起草简短英文申诉信，也可按要求将已写好的文本原样上传至 cross-device-text 仓库，方便跨设备复制。
---

# AdMob 申诉文本与跨设备归档

## 写申诉信

从当前通知中提取应用全名、被标记的版本和政策原因，从用户说明中取得希望 AdMob 复审的版本。核对版本号各自指向哪次发布。若某个字段看不清，可略去不影响复审请求的信息，仅在缺失信息会改变信意时追问。

输出可直接粘贴的简短英文信。以 `Dear AdMob Policy Team,` 开头，用一两句说明通知涉及的问题，请求复审指定版本，并以符合政策为恢复广告投放的条件。结尾可用 `Thank you for your review.`。

整改信息的详略跟随用户提供的事实。比如用户只提供新版号时，直接请求复审即可。若用户明确说明新版已移除引导页广告，可以写 `We removed ads from the onboarding screens in version …`。将这项修改限定在引导页。关于上架、合规和审核结果的陈述也应有对应依据。

## 上传已定稿文本

仅要求写稿时，在对话中交付正文。用户指示上传到跨设备仓库时，使用 Git 将指定正文推送到公开仓库 `https://git.mob.cool/chao.fan/cross-device-text.git` 的 `main` 分支。已有成稿按原文保存，保留标点、版本号和空行。用户同时要求撰写和上传时，一次完成两步。

1. 优先使用 `C:\Users\yilin-east\Documents\ChatGPT\MobGit\cross-device-text`，核对远端与分支并同步远端状态。有无关改动或其他暂存内容时可从远端另建干净检出。
2. 每份文本各存一份 UTF-8 文件。申诉信沿用 `texts/<app-slug>-admob-appeal-<复审版本>.txt`，其他文本按主题命名。明确修订旧稿时更新原文件。同名同文的重复上传复用原链接，同版本的不同稿件另取有辨识度的文件名。
3. 在 `README.md` 追加指向新文件的相对链接，标题含应用、版本和用途。只提交涉及的正文和目录项。若推送期间远端有新提交，基于最新 `main` 合并目录增量后再推送。
4. 核对远端提交包含完整原文、目录链接指向对应文件，并返回文件页和纯文本链接。纯文本链接格式为 `https://git.mob.cool/chao.fan/cross-device-text/raw/branch/main/<文件路径>`。
