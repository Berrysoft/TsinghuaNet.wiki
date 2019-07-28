清华大学校园网比较特殊，分为三种连接方式：Net、Auth4、Auth6。有线网一般对应Auth4，无线网的连接方式因SSID而异。

本客户端的会根据网络环境自动判断连接方式。CLI版本与Eto版本使用较不准确的Ping方法，而XF版本使用较为准确的SSID判断方法。二者的基础代码均可在[INetStatus.cs](https://github.com/Berrysoft/TsinghuaNet/blob/master/TsinghuaNet/Models/INetStatus.cs)中找到。这个文件中的代码同时给出了比较有代表性的SSID对应的连接方式，可自行参考。

XF版本还会响应网络状态改变的事件，自行更改连接方式。
