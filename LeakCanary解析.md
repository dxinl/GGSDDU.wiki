# LeakCanary 解析

***"A small leak will sink a great ship."*** - Benjamin Franklin

【目录】
* [离线配置](#离线配置)
  * [下载离线aar包及依赖文件](#下载离线aar包及依赖文件) 
  * [加入项目中](#加入项目中)
  * [编辑gradle文件](#编辑gradle文件)
* [源码分析](#源码分析)
  * [判断是否泄露](#判断是否泄露)
  * [查找最短强引用路径](#查找最短强引用路径)

## 离线配置
> 在线配置根据[LeakCanary Github](https://github.com/square/leakcanary/blob/master/README.md)上的指引即可完成。不过因为公司一些不可描述的限制，我只能使用离线配置来引入LeakCanary。

### 下载离线aar包及依赖文件
首先从Maven上下载LeakCanary的aar包以及依赖的jar包，共有以下五个文件：
* [leakcanary-android.aar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-android)
* [leakcanary-watcher.jar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-watcher)
* [leakcanary-analyzer.jar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-analyzer)
* [leakcanary-android-no-op.aar](http://mvnrepository.com/artifact/com.squareup.leakcanary/leakcanary-android-no-op)
* [haha.jar](http://mvnrepository.com/artifact/com.squareup.haha/haha)

### 加入项目中
在工程中建立一个目录，可以跟```src```、```res```等目录同级，比如```YourProject/leakcanary/```，然后将上述五个文件放到此目录下。

### 编辑gradle文件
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

## 源码分析
> 对 LeakCanary 和 HAHA 的源码进行分析。

### 判断是否泄露
先上一张时序图：

![SequenceDiagram](https://github.com/dxinl/GGSDDU/blob/master/images/%E7%9B%91%E8%A7%86%E6%97%B6%E5%BA%8F%E5%9B%BE.jpg)
其关键代码片段如下：
```java
  /** RefWatcher.java */

  /** 当我们要监视一个对象是否存在泄露时，会调用这个方法 */
  public void watch(Object watchedReference) {
    watch(watchedReference, "");
  }

  public void watch(Object watchedReference, String referenceName) {
    // ...
    // 随机生成一个key，保证key的唯一性
    String key = UUID.randomUUID().toString();
    // 将key保存在 Set 中
    retainedKeys.add(key);
    // 创建WeakReference，key是联系 reference 对象和 retainedKeys 的纽带
    final KeyedWeakReference reference =
        new KeyedWeakReference(watchedReference, key, referenceName, queue);

    // 异步判断对象是否存在泄露
    ensureGoneAsync(watchStartNanoTime, reference);
  }

  /** 异步方法 */
  private void ensureGoneAsync(final long watchStartNanoTime, final KeyedWeakReference reference) {
    watchExecutor.execute(new Retryable() {
      @Override public Retryable.Result run() {
        return ensureGone(reference, watchStartNanoTime);
      }
    });
  }

  /** 检查是否存在泄漏 */
  @SuppressWarnings("ReferenceEquality") // Explicitly checking for named null.
  Retryable.Result ensureGone(final KeyedWeakReference reference, final long watchStartNanoTime) {
    // ...
    // 首先将已回收的对象对应的key从retainedKeys中移除
    removeWeaklyReachableReferences();

    // 如果正在debug断点调试，则延迟执行检查（因为断点会影响准确性）
    if (debuggerControl.isDebuggerAttached()) {
      // The debugger can create false leaks.
      return RETRY;
    }
    // 通过判断retainedKeys中是否还包含当前的key来判断当前对象是否被回收，
    // 如果已被回收，则返回DONE
    if (gone(reference)) {
      return DONE;
    }
    // 如果没有被回收，则触发一次GC
    gcTrigger.runGc();
    // 再次将一挥手的对象对应的key从retainedKeys中移除
    removeWeaklyReachableReferences();
    // 再次判断是否被回收
    // 如果被回收则返回DONE，结束
    // 如果没有被回收，则需要查找造成泄漏的引用链中最短的一条（一个对象可能被多个对象引用，所以造成泄漏的地方可能不止一处）
    if (!gone(reference)) {
      // ...
      // 获取堆内存镜像文件，最终调用的是Debug#dumpHprofData(String)方法来获取内存镜像
      File heapDumpFile = heapDumper.dumpHeap();
      if (heapDumpFile == RETRY_LATER) {
        // Could not dump the heap.
        return RETRY;
      }
      long heapDumpDurationMs = NANOSECONDS.toMillis(System.nanoTime() - startDumpHeap);
      // 启动分析服务
      heapdumpListener.analyze(
          new HeapDump(heapDumpFile, reference.key, reference.name, excludedRefs, watchDurationMs,
              gcDurationMs, heapDumpDurationMs));
    }
    return DONE;
  }

  private boolean gone(KeyedWeakReference reference) {
    return !retainedKeys.contains(reference.key);
  }

  private void removeWeaklyReachableReferences() {
    // WeakReferences are enqueued as soon as the object to which they point to becomes weakly
    // reachable. This is before finalization or garbage collection has actually happened.
    KeyedWeakReference ref;
    while ((ref = (KeyedWeakReference) queue.poll()) != null) {
      retainedKeys.remove(ref.key);
    }
  }
```

### 查找最短强引用路径
查找最短强引用路径的流程如下图：
![Shortest Strong Reference Path](https://github.com/dxinl/GGSDDU/blob/master/images/%E6%9C%80%E7%9F%AD%E5%BC%95%E7%94%A8%E9%93%BE%E6%9F%A5%E6%89%BE.png)

首先来看一下分析服务是如何启动的：
```java
  /** RefWatcher#ensureGone(KeyedWeakReference, long) */
  // 启动分析服务
  heapdumpListener.analyze(
      new HeapDump(heapDumpFile, reference.key, reference.name, excludedRefs, watchDurationMs,
          gcDurationMs, heapDumpDurationMs));
```

上述代码执行后，会调用```ServiceHeapDumpListener#analyze(HeapDump)```，继而调用```HeapAnalyzerService#runAnalysis(Context, HeapDump, Class<? extends AbstractAnalysisResultService>)```
```java
  public static void runAnalysis(Context context, HeapDump heapDump,
      Class<? extends AbstractAnalysisResultService> listenerServiceClass) {
    Intent intent = new Intent(context, HeapAnalyzerService.class);
    intent.putExtra(LISTENER_CLASS_EXTRA, listenerServiceClass.getName());
    intent.putExtra(HEAPDUMP_EXTRA, heapDump);
    context.startService(intent);
  }
```

```HeapAnalyzerService```是一个```IntentService```，来看一下它的```onHandleIntent```方法:
```java
  @Override protected void onHandleIntent(Intent intent) {
    // ...
    String listenerClassName = intent.getStringExtra(LISTENER_CLASS_EXTRA);
    HeapDump heapDump = (HeapDump) intent.getSerializableExtra(HEAPDUMP_EXTRA);

    // 创建HeapAnalyzer
    HeapAnalyzer heapAnalyzer = new HeapAnalyzer(heapDump.excludedRefs);
 
    // 调用HeapAnalyzer分析内存泄露路径
    AnalysisResult result = heapAnalyzer.checkForLeak(heapDump.heapDumpFile, heapDump.referenceKey);
    // 发送结果
    AbstractAnalysisResultService.sendResultToListener(this, listenerClassName, heapDump, result);
  }
```

**```HeapAnalyzer#checkForLeak(File, String)```是查找最短强引用路径的开端。**
```java
  /**
   * 使用上文提到的使用UUID.randomUUID()方法生成的key来获取到泄露的对象实例，然后
   * 计算从该实例到达GC Roots的最短强引用路径
   */
  public AnalysisResult checkForLeak(File heapDumpFile, String referenceKey) {
    // ...
    try {
      HprofBuffer buffer = new MemoryMappedFileBuffer(heapDumpFile);
      HprofParser parser = new HprofParser(buffer);
      Snapshot snapshot = parser.parse();
      // 从内存镜像中获取所有的GC Roots，并将它们添加到一个集合中
      deduplicateGcRoots(snapshot);

      // 使用反射，通过key找到泄露的对象实例
      Instance leakingRef = findLeakingReference(referenceKey, snapshot);

      // False alarm, weak reference was cleared in between key check and heap dump.
      if (leakingRef == null) {
        return noLeak(since(analysisStartNanoTime));
      }

      // 查找泄露路径
      return findLeakTrace(analysisStartNanoTime, snapshot, leakingRef);
    } catch (Throwable e) {
      return failure(e, since(analysisStartNanoTime));
    }
  }

  private AnalysisResult findLeakTrace(long analysisStartNanoTime, Snapshot snapshot, Instance leakingRef) {
    // ShortestPathFinder类是查找最短强引用路径的核心
    ShortestPathFinder pathFinder = new ShortestPathFinder(excludedRefs);
    ShortestPathFinder.Result result = pathFinder.findPath(snapshot, leakingRef);

    // 根据查找的结果，建立泄露路径
    LeakTrace leakTrace = buildLeakTrace(result.leakingNode);

    String className = leakingRef.getClassObj().getClassName();

    // Side effect: computes retained size.
    snapshot.computeDominators();

    Instance leakingInstance = result.leakingNode.instance;

    long retainedSize = leakingInstance.getTotalRetainedSize();

    // TODO: check O sources and see what happened to android.graphics.Bitmap.mBuffer
    if (SDK_INT <= N_MR1) {
      retainedSize += computeIgnoredBitmapRetainedSize(snapshot, leakingInstance);
    }

    return leakDetected(result.excludingKnownLeaks, className, leakTrace, retainedSize,
        since(analysisStartNanoTime));
  }
```

**```ShortestPathFinder#findPath(Snapshot, Instance)```查找最短强引用路径**：
```java
  Result findPath(Snapshot snapshot, Instance leakingRef) {
    // ...
    // 将上面找到的所有GC Roots添加到队列中
    enqueueGcRoots(snapshot);
    // ...
    LeakNode leakingNode = null;
    // 使用广度优先搜索遍历引用“森林”（如果将引用图理解成是每条Edge的长度都为1的有向图，
    // 这里就是使用类似Dijkstra算法的方法来寻找最短路径，越在队列后面的，距离GC Roots越远）
    while (!toVisitQueue.isEmpty() || !toVisitIfNoPathQueue.isEmpty()) {
      LeakNode node;
      if (!toVisitQueue.isEmpty()) {
        node = toVisitQueue.poll();
      } else {
        node = toVisitIfNoPathQueue.poll();
        if (node.exclusion == null) {
          throw new IllegalStateException("Expected node to have an exclusion " + node);
        }
        excludingKnownLeaks = true;
      }

      // Termination
      if (node.instance == leakingRef) {
        leakingNode = node;
        break;
      }

      // 因为一个对象可以被多个对象引用，以GC Root为根的引用树
      // 并不是严格意义上的树，所以如果已经遍历过当前对象，就跳过
      if (checkSeen(node)) {
        continue;
      }

      // 下面是根据当前引用节点的类型，分别找到它们所引用的对象
      if (node.instance instanceof RootObj) {
        visitRootObj(node);
      } else if (node.instance instanceof ClassObj) {
        visitClassObj(node);
      } else if (node.instance instanceof ClassInstance) {
        visitClassInstance(node);
      } else if (node.instance instanceof ArrayInstance) {
        visitArrayInstance(node);
      } else {
        throw new IllegalStateException("Unexpected type for " + node.instance);
      }
    }
    // 返回查找结果
    return new Result(leakingNode, excludingKnownLeaks);
  }

  /** 以类对象为例，会找到当前实例的所有对象成员，将它们添加到队列中 */
  private void visitClassInstance(LeakNode node) {
    ClassInstance classInstance = (ClassInstance) node.instance;
    Map<String, Exclusion> ignoredFields = new LinkedHashMap<>();
    ClassObj superClassObj = classInstance.getClassObj();
    Exclusion classExclusion = null;
    // 将设置的不检查泄露的对象记录下来（默认是SDK中的一些对象，比如 Message, InputMethodManager等）
    while (superClassObj != null) {
      Exclusion params = excludedRefs.classNames.get(superClassObj.getClassName());
      if (params != null) {
        // true overrides null or false.
        if (classExclusion == null || !classExclusion.alwaysExclude) {
          classExclusion = params;
        }
      }
      Map<String, Exclusion> classIgnoredFields =
          excludedRefs.fieldNameByClassName.get(superClassObj.getClassName());
      if (classIgnoredFields != null) {
        ignoredFields.putAll(classIgnoredFields);
      }
      superClassObj = superClassObj.getSuperClassObj();
    }

    if (classExclusion != null && classExclusion.alwaysExclude) {
      return;
    }

    for (ClassInstance.FieldValue fieldValue : classInstance.getValues()) {
      Exclusion fieldExclusion = classExclusion;
      Field field = fieldValue.getField();
      // 如果成员不是对象，则忽略
      if (field.getType() != Type.OBJECT) {
        continue;
      }
      Instance child = (Instance) fieldValue.getValue();
      String fieldName = field.getName();
      Exclusion params = ignoredFields.get(fieldName);
      // If we found a field exclusion and it's stronger than a class exclusion
      if (params != null && (fieldExclusion == null || (params.alwaysExclude
          && !fieldExclusion.alwaysExclude))) {
        fieldExclusion = params;
      }
      enqueue(fieldExclusion, node, child, fieldName, INSTANCE_FIELD);
    }
  }

```

