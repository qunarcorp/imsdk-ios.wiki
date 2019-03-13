## Cocoapods集成
###### QIMSDK最低支持iOS9系统

**我们建议你通过 Cocoapods 来进行 QIMSDK 的集成**
#### **默认依赖React-Native的CocoaPods集成**


1. 在Podfile中加入以下内容：
 
		source 'https://github.com/qunarcorp/libqimkit-ios-cook.git'
		
    	target 'YourApp' do
    	
	        pod 'QIMUIKit', '~> 2.0'
	     
	        project 'qunarChatIphone/qunarChatIphone.project'
	    
		    pod 'yoga', :path => './node_modules/react-native/ReactCommon/yoga'
		    pod 'Folly', :podspec => './node_modules/react-native/third-party-podspecs/Folly.podspec'
		    
		    pod 'React',
		    :path => './node_modules/react-native',
		    :subspecs => [
		    'Core',
		    'RCTImage',
		    'RCTNetwork',
		    'RCTText',
		    'RCTWebSocket',
		    'RCTLinkingIOS',
		    'RCTSettings',
		    'RCTVibration',
		    'RCTAnimation',
		    'ART',
		    'RCTGeolocation',
		    'RCTActionSheet',
		    'DevSupport',
		    'CxxBridge',
		    ]
		    pod 'react-native-image-picker', :path => './node_modules/react-native-image-picker'
		    pod 'RNSVG', :path => './node_modules/react-native-svg'
		    pod 'RNVectorIcons', :path => './node_modules/react-native-vector-icons'
	    end
	    
	    post_install do |installer_representation|
    
	    installer_representation.pods_project.targets.each do |target|
        
        if target.name.include? "YourApp" then
            puts "Adding app icons for #{target.name}"
            copy_pods_resources_path = "Pods/Target Support Files/#{target.name}/#{target.name}-resources.sh"
            string_to_replace = '--compile "${BUILT_PRODUCTS_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}"'
            assets_compile_with_app_icon_arguments = '--compile "${BUILT_PRODUCTS_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}" --app-icon "${ASSETCATALOG_COMPILER_APPICON_NAME}" --output-partial-info-plist "${BUILD_DIR}/assetcatalog_generated_info.plist"'
            text = File.read(copy_pods_resources_path)
            new_contents = text.gsub(string_to_replace, assets_compile_with_app_icon_arguments)
            File.open(copy_pods_resources_path, "w") {|file| file.puts new_contents }
        end
	        if target.name.include? "YourApp" then
	            target.build_configurations.each do |config|
	                config.build_settings['APPLICATION_EXTENSION_API_ONLY'] = 'NO'
	                config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] = '$(inherited) COCOAPODS=1 QIMWebRTCEnable=1 QIMNoteEnable=1 QIMLogEnable=1 QIMAudioEnable=1 QIMZipEnable=1 QIMPinYinEnable=1 QIMOPSRNEnable=1 QIMRNEnable=1'
	            end
		    end
		end

2. 拷贝IMSDK-iOS根目录下的package.json文件到你项目根目录
3. 在项目根目录执行 `npm install && pod install`

#### **不依赖React-Native的CocoaPods集成**

1. 在Podfile中加入以下内容：
 
		source 'https://github.com/qunarcorp/libqimkit-ios-cook.git'
		
    	target 'YourApp' do
    	
	        pod 'QIMUIKit', '~> 2.0'
	    end
	    
	    post_install do |installer_representation|
    
	    installer_representation.pods_project.targets.each do |target|
        
        if target.name.include? "YourApp" then
            puts "Adding app icons for #{target.name}"
            copy_pods_resources_path = "Pods/Target Support Files/#{target.name}/#{target.name}-resources.sh"
            string_to_replace = '--compile "${BUILT_PRODUCTS_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}"'
            assets_compile_with_app_icon_arguments = '--compile "${BUILT_PRODUCTS_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}" --app-icon "${ASSETCATALOG_COMPILER_APPICON_NAME}" --output-partial-info-plist "${BUILD_DIR}/assetcatalog_generated_info.plist"'
            text = File.read(copy_pods_resources_path)
            new_contents = text.gsub(string_to_replace, assets_compile_with_app_icon_arguments)
            File.open(copy_pods_resources_path, "w") {|file| file.puts new_contents }
        end
	        if target.name.include? "YourApp" then
	            target.build_configurations.each do |config|
	                config.build_settings['APPLICATION_EXTENSION_API_ONLY'] = 'NO'
	                config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] = '$(inherited) COCOAPODS=1 QIMWebRTCEnable=1 QIMNoteEnable=1 QIMLogEnable=1 QIMAudioEnable=1 QIMZipEnable=1 QIMPinYinEnable=1 QIMRNEnable=1'
	            end
		    end
		end

2. 在项目根目录执行 `pod install`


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

* 获取登录需要的导航信息
	
  `BOOL success = [[QIMKit sharedInstance] qimNav_updateNavigationConfigWithDomain:@"qim.com" WithUserName:@"san.zhang"];`
			
* 账号密码登录账号

  `[[QIMKit sharedInstance] loginWithUserName:@"san.zhang" WithPassWord:@"abcdef"];`

