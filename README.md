# BBEE PuerTS 插件

这里提供 BBEE Mod 游戏内插件管理器使用的公开签名包。各版本的 SDK 和游戏兼容信息见游戏内安装确认页。

## 可安装插件

| 插件 | 版本 | 生效方式 |
| --- | --- | --- |
| 场景编辑器 | 1.1.0 | 首次打开页面时加载。已运行时切换版本需重启。 |
| 角色材质覆盖 | 1.0.0 | 游戏启动时激活，包含角色材质覆盖和材质配置目录两个页面。 |
| 角色虚拟输入 | 1.0.0 | 游戏启动时激活。 |
| 大厅 Avatar 配色 | 1.0.0 | 游戏启动时激活。 |
| 调色工坊 | 1.0.0 | 游戏启动时激活。 |
| 指定场景训练 | 1.0.0 | 首次打开页面时加载。可退出插件创建的离线训练并直接返回大厅。 |
| 怪物生成 | 1.1.0 | 首次打开页面时加载。选中后可预览怪物外观，支持离线刷怪和友军观战。 |
| 角色切换 | 1.0.0 | 首次打开页面时加载。支持在离线战斗中切换角色及返回原角色。 |
| 结局播放 | 1.0.0 | 首次打开页面时加载。播放会写入结局记录并返回登录界面。 |

怪物生成 1.1.0 需要插件 SDK 1.3.0 或兼容的 1.x 宿主，清单不限定游戏 FullVersion。SDK 1.2 的玩家仍可安装怪物生成 1.0.0。其他已发布插件继续使用原有兼容范围。按需加载的插件已在本次运行中激活时，切换版本后请重启游戏。

## 在游戏内安装和更新

1. 使用当前 BBEE Mod 宿主，打开 ImGui 的「开发者工具 → 插件管理」。页面首次打开时会检查 GitHub，也可点「检查 GitHub 插件和更新」重新检查。
2. 在「GitHub 可安装插件」选择要下载的插件。核对签名、版本、兼容范围和权限，点「安装并启用」。启动插件安装、启用、更新或回退后需要重启游戏。
3. 屏幕中央三指短触或按左 Ctrl + F10，打开游戏内开发者工具抽屉并选择插件页面。
4. 新版本会显示在对应的「已安装插件」条目下。更新停用的插件会保留停用状态。可选择「回退到」切换至保留的版本。

「停用」会保留安装包。「卸载插件」会删除全部已安装版本，保留场景 Recipe、Redirect 配置和本地调色方案。启动插件停用或卸载后请重启游戏，以彻底恢复游戏状态。也可从下表获取签名包，在插件管理中选择文件导入。

| 插件 | 离线安装包 |
| --- | --- |
| 场景编辑器 | [1.1.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/scene-editor-v1.1.0/scene-editor.bbeeplugin) |
| 角色材质覆盖 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/actor-material-override-v1.0.0/org.bbeemod.actor-material-override-1.0.0.bbeeplugin) |
| 角色虚拟输入 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/actor-virtual-input-v1.0.0/org.bbeemod.actor-virtual-input-1.0.0.bbeeplugin) |
| 大厅 Avatar 配色 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/avatar-skin-colors-v1.0.0/org.bbeemod.avatar-skin-colors-1.0.0.bbeeplugin) |
| 调色工坊 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/palette-workshop-v1.0.0/org.bbeemod.palette-workshop-1.0.0.bbeeplugin) |
| 指定场景训练 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/scene-training-v1.0.0/org.bbeemod.scene-training-1.0.0.bbeeplugin) |
| 怪物生成 | [1.1.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/monster-spawn-v1.1.0/org.bbeemod.monster-spawn-1.1.0.bbeeplugin) · [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/monster-spawn-v1.0.0/org.bbeemod.monster-spawn-1.0.0.bbeeplugin) |
| 角色切换 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/role-switch-v1.0.0/org.bbeemod.role-switch-1.0.0.bbeeplugin) |
| 结局播放 | [1.0.0 .bbeeplugin](https://github.com/LevEr52/bbeemod-plugins/releases/download/ending-playback-v1.0.0/org.bbeemod.ending-playback-1.0.0.bbeeplugin) |

玩家无需 GitHub 登录、Developer Mode、Inspector 或手机 MCP。插件与游戏共享脚本环境，请只安装可信代码。

## 发布插件

上传由项目发布密钥签名的 .bbeeplugin 附件，确认其可匿名下载。随后在 [catalog.json](catalog.json) 登记插件 ID、名称、版本、Release 标签、附件名称与 SHA-256。基础版本登记在 `plugins`。需要不同 SDK 的版本登记在 `sdkReleases`，并填写与签名清单一致的 `hostApi`。SDK 1.3 及以上会给出匹配的最高版本，旧宿主仍可使用基础版本。
