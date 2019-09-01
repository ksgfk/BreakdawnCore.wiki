# 打包AB包
快速打包AB包，自动处理依赖，保证资源不会重复~~如果没bug的话~~
## 用法
* 编辑器中，在`Assets/Resources`文件夹下右键，依次点击`Create` `CreateExportABConfig`新建一个配置表。
* Export Path:默认`Assets/StreamingAssets`（目前只支持这个路径QwQ）
* All Prefab Paths:预制体导出路径。
* All AB File Dir:所有需要打包资源的路径，Name表示打包后的包名，Path是路径
  * 例:`Name:shaders` `Assets/Shaders`
* 填写完毕后，依次点击`Breakdawn` `构建 Asset Bundle`
* 等待，可以去泡一杯茶
* 然后就能看到Export Path下出现了很多文件
## 可能会添加的功能
* GUI打包
* 自定义导出路径
## 注意事项
* 如果All AB File Dir的路径里包含.cs文件，会自动忽略它
## 源码位置
[ExportAssetBundle](https://github.com/ksgfk/BreakdawnCore/blob/master/Assets/Plugins/Breakdawn.Unity/Editor/ExportAssetBundle.cs)