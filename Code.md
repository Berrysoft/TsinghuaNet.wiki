## TsinghuaNet
这个项目提供联网的基本功能，以及GUI项目共同用到的Model和View Model。GUI项目只需要实现View，代码大大简化。

文件夹下有两个项目文件，`TsinghuaNet.Standard`的目标只有 .NET Standard 2.0，是为了规避CI中MSBuild的bug。

## TsinghuaNet.CLI
命令行程序。

只发布了AOT的版本，是因为比较方便。尽管corert仍处在Alpha阶段，编译这个程序还是没有问题的。

## TsinghuaNet.Eto
桌面平台。

我曾经使用Avalonia构建桌面平台程序，但是这个框架的控件是自行绘制的，一方面bug相对较多，另一方面不够native。于是选择了Eto.Forms。

### TsinghuaNet.Eto.WPF
发布了 .NET Framework 4.8与 .NET Core 3.0 (SCE)两个版本，是考虑到有人不喜欢安装多余的软件（即使是runtime）。
### TsinghuaNet.Eto.Gtk
同样只有SCE版本，是因为Linux用户大多数不太清楚这么多.NET该装哪个。
### TsinghuaNet.Eto.Mac
目前是运行在Mono上的 .NET Framework 4.7.2。这个版本方便在Mac上编译。考虑到 Eto.Platform.Mac64 即将移植到 .NET Core，未来也是要使用 .NET Core的。

不需要担心MonoMac，这里用的是64位版本，不会被砍的。

## TsinghuaNet.XF
移动平台。

曾经尝试使用Uno，但是这个框架功能还不完善，速度慢，动画卡，安装包大。最后还是选择了Xamarin.Forms。但是这个版本和最初的那个（曾经叫做TsinghuaNet.CrossPlatform）已经完全不同了。

所有的图标使用的是Segoe MDL2 Assets字体。

### TsinghuaNet.XF.UWP
在保证了跨平台的情况下，仍然保留了后台刷新磁贴（可惜的是它好像要被砍了）和后台自动登录的功能，在各个平台是最方便的。

唯一可惜的是图表暂时没有实现，也许以后会添上的。
### TsinghuaNet.XF.Android
尝试添加一个Widget，但是失败了。Help wanted!
### TsinghuaNet.XF.iOS
尽管没有发布计划（见[[iOS说明|iOS]]），仍然尽量保证能够正常使用。
