# 真实之镜 (Real Mirror)

一个最小可行版本的 Android “真实之镜”应用。打开应用后会自动调用前置摄像头进行实时预览，并通过对预览视图执行一次水平翻转，抵消前置摄像头默认镜像效果，让你看到更接近别人视角中的自己。

## 功能

- 自动请求相机权限
- 使用前置摄像头实时预览
- 取消前置预览的镜像显示
- 使用自定义应用图标
- 提供可直接安装测试的 debug APK

## 技术栈

- Kotlin
- Jetpack Compose
- Jetpack CameraX
- Android Gradle Plugin

## 核心实现

预览层使用 CameraX `PreviewView`，再通过 `scaleX = -1f` 对承载预览的 View 做水平翻转：

```kotlin
PreviewView(context).apply {
    scaleType = PreviewView.ScaleType.FILL_CENTER
    implementationMode = PreviewView.ImplementationMode.COMPATIBLE
    scaleX = -1f
}
```

这样不需要逐帧处理图像，预览延迟基本保持为系统相机预览延迟。

## 直接安装

下载仓库中的 APK：

```text
dist/real-mirror-debug.apk
```

这是 debug 签名包，适合手机测试。安装时如果系统提示“未知来源应用”，需要允许当前文件管理器或浏览器安装 APK。

## 从源码构建

在 Android Studio 中打开仓库，或在命令行执行：

```powershell
.\gradlew.bat :app:assembleDebug
```

构建产物会输出到：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 权限

应用只声明并请求相机权限：

```xml
<uses-permission android:name="android.permission.CAMERA" />
```
