# QIMSDK二次开发示例（Demo见 [IMSDK-iOS IMSDKPrivateFork 分支](https://github.com/qunarcorp/imsdk-ios)）
1. Fork各个组件
2. 下载各个组件库代码到你的项目根目录
   ```
   git clone https://github.com/qunarcorp/libqimcommon-ios
   git clone https://github.com/qunarcorp/libqimcommoncategories-ios.git
   git clone https://github.com/qunarcorp/libqimdatabase-ios.git
   git clone https://github.com/qunarcorp/libqimgeneralmodule-ios.git
   git clone https://github.com/qunarcorp/libqimkitvendor-ios.git
   git clone https://github.com/qunarcorp/libqimopenssl-ios.git
   git clone https://github.com/qunarcorp/libqimuikit-ios.git
   ```
3. 修改Podfile文件
   ```
    $debug = ENV['debug']
    if $debug
      puts '本地debug方式'
      pod 'QIMUIKit', path: './libqimuikit-ios'
      pod 'QIMGeneralModule', path: './libqimgeneralmodule-ios'
      pod 'QIMCommon', path: './libQIMCommon-iOS'
      pod 'QIMKitVendor', path: './libqimkitvendor-ios'
      pod 'QIMDataBase', path: './libqimdatabase-ios'
      pod 'QIMCommonCategories', path: './libqimcommoncategories-ios'

    else
      puts '线上release方式'
      pod 'QIMUIKit', '~> 2.0'
    end
   ```
4. 在项目根目录执行`debug=1 pod install`
5. 为了防止宿主项目git size变的过大，可以在.gitignore中过滤各个组件库
6. 修改你需要修改的代码，然后提交到你fork的组件库仓库