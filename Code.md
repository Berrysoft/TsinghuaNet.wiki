## TsinghuaNet
这个项目提供联网的基本功能，以及 GUI 项目共同用到的 Model 和 View Model。GUI 项目只需要实现 View，代码大大简化。

## TsinghuaNet.XF
只计划支持移动平台。桌面平台请去 [tunet-rust](https://github.com/Berrysoft/tunet-rust)。

曾经尝试使用 Uno，但是这个框架功能当时还不完善，速度慢，动画卡，安装包大。
最后还是选择了 Xamarin.Forms。但是这个版本和最初的那个（曾经叫做 TsinghuaNet.CrossPlatform）已经完全不同了。

在生态完善后，也许会考虑移植到 MAUI。

所有的图标使用的是 Segoe Fluent Icons 字体。

### TsinghuaNet.XF.UWP
在保证了跨平台的情况下，仍然保留了后台刷新磁贴（可惜的是它好像要被砍了）和后台自动登录的功能，在各个版本中是最方便的。
### TsinghuaNet.XF.Android
有一个 Widget，和磁贴的功能差不多。
### TsinghuaNet.XF.iOS
只能使用有些复杂的旁加载（见 [[iOS 说明|iOS]]）。
