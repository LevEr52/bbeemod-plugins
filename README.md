# BBEE PuerTS 插件

这里提供 BBEE Mod 游戏内插件管理器使用的公开签名包。场景编辑器 1.1.0 支持游戏 FullVersion 1.1.8.146975.5。

## 在游戏内安装和更新

1. 使用支持 GitHub 插件目录的 BBEE Mod 宿主，打开 ImGui 的「开发者工具 → 插件管理」。页面首次打开时会检查 GitHub，也可点「检查 GitHub 插件和更新」重新检查。
2. 在「GitHub 可安装插件」选择要下载的插件。核对签名、版本、游戏构建和权限，点「安装并启用」。
3. 场景编辑器在游戏内开发者工具抽屉中打开。屏幕中央三指短触，或用左 Ctrl + F10。
4. 新版本会显示在对应的「已安装插件」条目下。更新停用的插件会保留停用状态。若场景编辑器在当前游戏进程中已打开过，切换版本后重启游戏。

可选择「回退到」切换至保留的版本。「停用」会保留安装包，「卸载插件」会删除全部已安装版本。也可在「选择文件导入」手动导入签名的 .bbeeplugin 文件。[场景编辑器安装包](https://github.com/LevEr52/bbeemod-plugins/releases/download/scene-editor-v1.1.0/scene-editor.bbeeplugin)

不需要 GitHub 登录、Developer Mode、Inspector 或手机 MCP。插件与游戏共享脚本环境，请只安装可信代码。

## 发布插件

上传由项目发布密钥签名的 .bbeeplugin 附件，确认其可匿名下载。随后在 [catalog.json](catalog.json) 为该插件新增或更新一项，填写签名清单中的插件 ID、名称、版本，填写 Release 标签、附件名称及附件 SHA-256。每个插件保留独立记录，游戏会在下一次检查时读取更新。
