## 特点

### 强网络相关，不在本地做缓存

### 所有网络文件操作都抽象跟本地文件操作一样

### 目前支持：local、webdav


## 常见问题

#### macOS自动打包失败
手动打包命令
```shell
create-dmg  --app-drop-link 400 100  FlowMark_0.1.0_aarch64.dmg   macos/FlowMark.app 
```
或者
```shell
./dmg/bundle_dmg.sh  --app-drop-link 400 100  FlowMark_0.1.0_aarch64.dmg   macos/FlowMark.app 
```