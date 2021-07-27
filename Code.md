## TsinghuaNet
这个项目提供联网的基本功能，以及 GUI 项目共同用到的 Model 和 View Model。GUI 项目只需要实现 View，代码大大简化。

## TsinghuaNet.CLI
命令行程序。

发布了 .NET Framework 和 Core 的版本，是因为比较方便。
由于 CoreRT（现在为 NativeAOT）对于反射等特性支持不佳，不再编译 native 版本。
如有需要，可以去使用 [tunet-rust](https://github.com/Berrysoft/tunet-rust)。

## TsinghuaNet.Eto
桌面平台。

我曾经使用 Avalonia 构建桌面平台程序，但是这个框架的控件是自行绘制的，一方面 bug 相对较多，另一方面不够 native。
于是选择了 Eto.Forms。

### TsinghuaNet.Eto.WPF
发布了 .NET Framework 4.8 与 .NET 5.0 两个版本。推荐使用 .NET Core 版本的，因为毕竟相关的优化更多。
### TsinghuaNet.Eto.Gtk
这个版本已经可以在 Windows 上运行了，但是还是推荐 WPF。
### TsinghuaNet.Eto.Mac
不需要担心 MonoMac，这里用的是 Eto.Forms 开发者维护的64位版本。

## TsinghuaNet.XF
移动平台。

曾经尝试使用 Uno，但是这个框架功能当时还不完善，速度慢，动画卡，安装包大。
最后还是选择了 Xamarin.Forms。但是这个版本和最初的那个（曾经叫做 TsinghuaNet.CrossPlatform）已经完全不同了。

在生态完善后，也许会考虑移植到 MAUI。

所有的图标使用的是 Segoe Fluent Icons 字体。

### TsinghuaNet.XF.UWP
在保证了跨平台的情况下，仍然保留了后台刷新磁贴（可惜的是它好像要被砍了）和后台自动登录的功能，在各个版本中是最方便的。
### TsinghuaNet.XF.Android
有一个 Widget，和磁贴的功能差不多。
### TsinghuaNet.XF.iOS
尽管没有发布计划（见 [[iOS 说明|iOS]]），仍然保证能够正常使用。
