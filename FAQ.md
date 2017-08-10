# BCOS常见问题

### 1. 在build路径运行"make -j2" 卡死

编译的过程中需要从网络上下载依赖的包，网络条件太差可能卡死。建议在网络条件良好的环境搭建bcos，或者从其他渠道下载依赖库包后拷贝到你的编译目标路径下。参见[issue：make -j2 运行卡死 ](https://github.com/bcosorg/bcos/issues/20)

BCOS平台也提供lib工程：https://github.com/bcosorg/lib

### 2.编译错误 Since WCDB is an Objective-C++ framework, for those files in your project that includes WCDB, you should rename their extension .m to .mm.

WCDB需要使用Objective-C++进行编译。将引用WCDB的文件需要修改文件名后缀为`.mm`。

在Xcode的`View`->`Navigators`->`Show Report Navigator`的`build`中，可以找到编译出错的文件。将其后缀名改为`.mm`即可。

### 3.`pod install`、`carthage update`、`git clone`等命令卡住

网络问题。这些操作需要访问国外的服务器，耐心等待或网络状况较好时再试。

### 4.Cocoapods无法搜到WCDB或搜到的版本不是最新的

Cocoapods本地缓存问题。需执行`pod repo update`更新本地缓存。若仍无法解决，则执行`rm -rf ~/Library/Caches/CocoaPods`删除缓存后再试。

### 5.在`offset`函数报错：'Expected parameter declarator'

其他库的代码存在不规范的宏定义，将offset定义为别的字符串了。

### 编译错误 'type_traints' file not found

C++库使用不正确，应使用C++11。将工程的`Build Settings`->`Language - C++`->`C++ Standard Library`改为`libc++`即可。

### 枚举类型报错：Cannot initialize return object of type 'XXXX' with an rvalue of type 'XXX'

有两种方式可以解决：

1. 在枚举类型前加上类型转换，如`(UITableViewCellEditingStyle)UITableViewCellEditingStyleDelete`
2. 将工程配置的`Build Settings`->`Language - C++`->`C++ Language Dialect`改为`GNU++98`

以上两种方法二选一即可。

### Xcode不出现代码提示

修改文件名后缀为`.mm`后，Xcode需要重建索引。重启Xcode或等待一段时间后可解决。

# WCDB Android常见问题

