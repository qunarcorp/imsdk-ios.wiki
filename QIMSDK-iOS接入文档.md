* QIMSDK最低支持iOS9系统
* 根据自己工程需要，下载对应版本的 QIM SDK，得到 ios_libs压缩包 文件，解压之后得到Frameworks和Header，将他们导入工程。

* 添加其他 QIM SDK 依赖库
	* MobileCoreServices.framework
	* SystemConfiguration.framework
	* AVFoundation.framwork
	* CoreTelephony.framework
	* CoreMedia.framework
	* AudioToolbox.framework
	* VideoToolbox.framework
	* CFNetWork.framework
	* libc++.tbd
	* libsqlite3.0.tbd
	* libz2.tbd
	* libiconv


***
* 在 Build Settings -> Other Linker Flags 里，添加选项 -ObjC

* 在需要使用即时通讯 QIMSDK 的地方 #import "QIMKitPublicHeader.h"

* 获取登录需要的导航信息
	
  `BOOL success = [[QIMKit sharedInstance] qimNav_updateNavigationConfigWithDomain:@"qim.com" WithUserName:@"san.zhang"];`
			
* 账号密码登录账号

  `[[QIMKit sharedInstance] loginWithUserName:@"san.zhang" WithPassWord:@"abcdef"];`

