## 1. ipv6测试不通过  
   https://github.com/istoreos/istoreos/issues/1172
## 2. 不小心卸载了系统的插件/系统组件升级到不兼容版本/修复系统组件  
  * 如果后台还能打开，istore还能用，那么从istore安装“SysTools工具集”（可以搜索SysTools），安装以后打开，选择“修复系统软件”，然后点击“执行”，完成以后会自动重启。
  * 如果后台不能打开，或者istore无法使用，那么打开终端，执行：
    ```bash
    wget -O /tmp/reset_rom_pkgs.run https://github.com/linkease/openwrt-app-actions/raw/refs/heads/main/applications/luci-app-systools/root/usr/share/systools/reset_rom_pkgs.run && \
    chmod 755 /tmp/reset_rom_pkgs.run && \
    /tmp/reset_rom_pkgs.run
    ```
    稍等，系统会自动重启  

## 3. Transmission下载导致死机  
  * 如果只是Transmission页面卡住，系统其他功能正常，那只是Transmission在创建文件，等文件创建完就会恢复。
  * 如果系统死机或者重启，可能是因为下载路径或临时文件路径设置到/tmp或/var里面，这两个是内存，要是把大文件下载到这里，肯定会导致系统死机
## 4. Transmission启动失败/下载失败  
    1. 可能是权限问题，如果不想了解细节，打开后台的“服务”-“Transmission”页面，在“全局配置”中，将“用户权限”和“组权限”都改成`root`。
    2. 如果还是启动失败，那么尝试重装Transmission，如果重装以后问题依旧，那么尝试“修复系统软件”
## 5. 日志中出现“symbol not found”  
    1. 尝试重装出问题的插件
    2. 如果重装以后问题依旧，那么尝试“修复系统软件”
