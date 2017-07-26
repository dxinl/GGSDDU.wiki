# LeakCanary 解析

***"A small leak will sink a great ship."*** - Benjamin Franklin

【目录】
* [离线配置](#离线配置)
> * [下载离线aar包及依赖文件](#下载离线aar包及依赖文件)
> * [加入项目中](#加入项目中)
> * [编辑gradle文件](#编辑gradle文件)
* [源码分析](#源码分析)

### 离线配置
> 在线配置根据[LeakCanary Github](https://github.com/square/leakcanary/blob/master/README.md)上的指引即可完成。不过因为公司一些不可描述的限制，我只能使用离线配置来引入LeakCanary。

#### 下载离线aar包及依赖文件
首先从Maven上下载LeakCanary的aar包以及依赖的jar包，共有以下五个文件：
* [leakcanary-android.aar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-android)
* [leakcanary-watcher.jar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-watcher)
* [leakcanary-analyzer.jar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-analyzer)
* [leakcanary-android-no-op.aar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-android-no-op)
* [haha.jar](http://mvnrepository.com/artifact/com.squareup.haha/haha)

#### 加入项目中
在工程中建立一个目录，可以跟```src```、```res```等目录同级，比如```YourProject/leakcanary/```，然后将上述五个文件放到此目录下。

#### 编辑gradle文件
在Project的```build.gradle```中加入以下代码：
```gradle
repositories {
  flatDir {
    // 这个路径就是上一步中建立的文件夹的相对路径
    dirs 'leakcanary'
  }
}
```

在Module的```build.gradle```中加入以下代码：
```gradle
dependencies {
  debugCompile fileTree(dir: 'leakcanary', include: '*.jar')
  // 以下两句的name是指文件名，具体名称视你的文件名而定。
  debugCompile (name: 'com.squareup.leakcanary-android', ext: 'aar')
  releaseCompile (name: 'com.squareup.leakcanary-android-no-op', ext: 'aar')
}
```

### 源码分析
> 对 LeakCanary 和 HAHA 的源码进行分析。

#### LeakCanary源码分析

#### HAHA源码分析
