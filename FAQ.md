1. ipv6测试不通过  
   https://github.com/istoreos/istoreos/discussions/646
2. 不小心卸载了系统的插件/系统组件升级到不兼容版本/修复系统组件  
   如果后台还能打开，istore还能用，那么从istore安装“SysTools工具集”（可以搜索SysTools），安装以后打开，选择“修复系统软件”，然后点击“执行”
3. Transmission下载导致死机  
  * 如果只是Transmission页面卡住，系统其他功能正常，那只是Transmission在创建文件，等文件创建完就会恢复。
  * 如果系统死机或者重启，可能是因为下载路径或临时文件路径设置到/tmp或/var里面，这两个是内存，要是把大文件下载到这里，肯定会导致系统死机
4. Transmission启动失败/下载失败  
  可能是权限问题，如果不想了解细节，打开后台的“服务”-“Transmission”页面，在“全局配置”中，将“用户权限”和“组权限”都改成`root`
