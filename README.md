# FTPEveryWhere 简体中文版（QuickMenuReborn 子插件）

PS Vita 常驻后台 FTP 服务器插件 **FTPEveryWhere** 的简体中文增强版，作为 QuickMenuReborn 的子插件运行，默认端口 1337。

- 原版项目：https://github.com/BenMitnicK/ftpeverywhere （原作者 teakhanirons）
- 运行框架：https://github.com/ibrahim778/quickmenureborn

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `ftpeverywhere_2.4_shelllaunch_cn.suprx` | 30,843 B | **推荐**，中文通知 + 打开目录（拉起 VitaShell 定位到最近传输目录） |
| `ftpeverywhere_2.1_auto_cn.suprx` | 25,137 B | 基础版，仅中文通知 + 自动启停，体积更小、行为更保守 |

## 在官方基础上做了什么

1. **通知中文化**：传输开始/结束通知改为中文，并通过 `utf8_to_utf16` 转换后交给 `sceNotificationUtilSendNotification`；按系统通知文本上限做截断保护，避免长文件名写坏缓冲区。
2. **通知不阻塞传输**：把通知调用移到独立线程（`ftpe_notify`），传输线程只投递请求，队列满则丢弃旧请求。此前在传输线程直接调用通知 API，传输 3 MB 就会卡死。
3. **最近目录跳转**：上传/下载成功后记录文件父目录，快捷菜单按钮可一键打开该目录——通过写入 `ux0:VitaShell/internal/lastdir.txt` 再拉起 VitaShell 实现。
4. **多目录历史**：`ux0:data/ftpeverywhere_dirs.txt` 保存最近 5 个不同目录，短按打开当前目录，长按切换下一个，并用中文通知提示「已切换到 x/y：目录名」。
5. **开机首次点击卡死的修复**：启动接口由 `sceAppMgrLaunchAppByUri(flags=0xFFFFF)` 改为 `sceAppMgrLaunchAppByName2ForShell`，避免 SceShell 等自身的死锁；并把启动动作移出 QuickMenuReborn 回调线程。

## 安装

1. 已安装 QuickMenuReborn；
2. 把选定的 `.suprx` 拷到 `ur0:/QuickMenuReborn/`，文件名为 `ftpeverywhere.suprx`；
3. 重启设备（或重启 SceShell）生效。

子插件**不需要**写进 `ur0:tai/config.txt`。

## 已知限制（如实说明）

- 系统通知只能显示文本，插件收不到通知点击事件，因此无法做到「点通知跳转」；本版改用快捷菜单按钮实现跳转。
- 写入 `lastdir.txt` 会覆盖 VitaShell 原来的「上次浏览位置」，且 VitaShell 仅在启动时读取该文件。
- 若点击按钮仍异常，建议回退到 `ftpeverywhere_2.1_auto_cn.suprx`。

## 署名

原版版权归 teakhanirons / BenMitnicK，QuickMenuReborn 归 ibrahim778；本仓库为中文汉化与功能增强，GPL-3.0 沿用上游许可。
