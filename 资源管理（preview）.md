# 资源管理（未深度测试）
**ResourceManager全部重写，本页面基本失效😢**

管理所有游戏内资源，包括加载、卸载、缓存、AB包加载卸载
## 用法
### 初始化管理者
* 方法原型:`void Init(string fileName, params string[] paths);`
* 参数fileName：配置表名称，默认（目前只能默认）`Paths.AssetConfig`
* 参数paths：配置表所在路径，不需要手动填写'/'符号
* 例：`ResourceManager.Instance.Init(Paths.AssetConfig, Paths.Assets, Paths.StreamingAssets);`
### 同步加载资源
* 方法原型：`void GetAsset<T>(ref UnityObjectInfo<T> result, string fileName, params string[] paths);`
* 参数result：返回的资源，传入参数必须是一个未初始化的字段
### 异步资源加载
* 方法原型：`AsyncAssetRequest GetAssetAsync(LoadComplete onComplete, string fileName, params string[] paths);`
* 参数onComplete：加载完成后的回调方法，建议在回调里使用`AsyncAssetRequest::GetAsset()`方法给字段赋值
### 资源回收
* 方法原型：`bool RecycleAsset<T>(ref UnityObjectInfo<T> obj, bool isCache = true);`
* 参数obj：已加载的资源，不可以是未初始化的
* 参数isCache：是否缓存资源，若传入false会直接销毁资源
## 注意事项
* 异步资源加载返回的是加载请求，可以调用`AsyncAssetRequest::IsDone`和`AsyncAssetRequest::Progress`查看加载进度，如果未加载完成就调用了`AsyncAssetRequest::GetAsset()`，啥都不会发生
## 例子
[GameStart](https://github.com/ksgfk/BreakdawnCore/blob/master/Assets/Scripts/GameStart.cs)
[AsyncTest](https://github.com/ksgfk/BreakdawnCore/blob/master/Assets/Scripts/AsyncTest.cs)
## 源码位置
[Resource](https://github.com/ksgfk/BreakdawnCore/tree/master/Assets/Plugins/Breakdawn.Unity/Resource)