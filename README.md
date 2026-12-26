# paper-review

多台电脑共用的 Codex 论文审稿技能。仅在此维护技能文件，论文工程与审稿报告保存在别处。

## Windows 安装

登录有权限访问本仓库的 GitHub 账号。在仓库的 Code 菜单复制 HTTPS 地址，在 PowerShell 中执行以下命令。若目标文件夹已存在，请先检查本地改动，避免覆盖。

```powershell
$url = Read-Host '请粘贴仓库 HTTPS 地址'
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
git clone $url "$HOME\.agents\skills\paper-review"
```

在论文工程中调用 `$paper-review audit EAAI` 只读审稿。plan 提供逐句修改，optimize 在工程副本上修改并尝试编译复审，final 做独立复审。

## 多电脑协作

在准备修改技能的电脑上先拉取更新。

```powershell
Set-Location "$HOME\.agents\skills\paper-review"
git pull --ff-only
```

完成修改后检查差异并提交。

```powershell
git add -- SKILL.md references agents assets README.md
git diff --cached
git commit -m "Update paper review workflow"
git push
```

另一台电脑执行上述拉取命令即可。分支出现冲突时保留两端修改并人工核对。此仓库用于本地 Codex，ChatGPT 中已安装的副本需另行更新。
