## 目录
- [2.寻找Proxy对象](#2.寻找Proxy对象)

在Androidxref中搜索IUsageStatsManager，会找到一个AIDL文件。

在Android系统中，一个AIDL文件在编译后，会生成一个同名的接口，这个接口继承IInterface，其中包含一个静态抽象内部类“Stub”，Stub中又有一个静态内部类“Proxy”。了解过AIDL机制的同学应该清楚，如果在一个Service使用AIDL进行跨进程通信，那么就需要实例化一个Stub对象，同样的，对于要与这个Service通信的客户端，也应该持有一个通过Stub.asInterface(IBinder)获得的Proxy对象。

那么，对于IUsageStatsManager这个AIDL文件，它的Stub和Proxy对象在哪里？

## 1.寻找Stub对象

在Androidxref网站中搜索发现，在UsageStatsService类中有一个内部类BinderService继承了IUsageStatsManager.Stub。这个类在UsageStatsService#onStart()中被实例化，并且作为参数，传递给了publishBinderService(String, IBinder)方法。
```java
// com.android.server.usage.UsageStatsService

    // ...
    public void onStart() {
        // ...
        publishBinderService(Context.USAGE_STATS_SERVICE, new BinderService);
    } 

    private final class BinderService extends IUsageStatsManager.Stub {
        // ...
    }

    // ...
```

```publishBinderService(String, IBinder)```是```UsageStatsManager```的父类```SystemService```实现的final方法，该方法最终调用了```ServiceManager#addService(String, IBinder, boolean)```方法。
```java
// com.android.server.SystemService

    // ...

    protected final void publishBinderService(String name, IBinder service) {
        publishBinderService(name, service, false);
    }

    protected final void publishBinderService(String name, IBinder service, boolean allowIsolated) {
        ServiceManager.addService(name, service, allowIsolated);
    }

    // ...
```
如果大家对Android系统服务的启动过程有了解的话，应该能够发现```ServiceManager#addService(String, IBinder, boolean)```方法正是系统服务的注册过程的一部分。因此可以确认，**UsageStatsService**就是我们在使用AIDL时的远程Service，BinderService就是Stub抽象类的具体实现类。

## 2.寻找Proxy对象

寻找Proxy对象就简单了。因为```UsageStatsService```是一个系统服务，所以我们可以从getSystemService入手。ContextImpl是Context的实现类，```ContextImpl#getSystemService(String)```实际上是调用了```SystemServiceRegistry#getSystemService(ContextImpl, String)```方法。

```Java
// android.app.ContextImpl

    // ...

    public Object getSystemService(String name) {
        return SystemServiceRegistry.getSystemService(this, name);
    }

    // ...
```
查看SystemServiceRegistry的代码可以发现，它使用了一个Map来保存Fetcher，并以服务的名称来作为key。
```Java
// android.app.SystemServiceRegistry

    // ...

    private static final HashMap<String, ServiceFetcher<?>> SYSTEM_SERVICE_FETCHERS = new HashMap<String, ServiceFetcher<?>>();

    // ...

    public static Object getSystemService(ContextImpl ctx, String name) {
        ServiceFetcher<?> fetcher = SYSTEM_SERVICE_FETCHERS.get(name);
        return fetcher != null ? fetcher.getService(ctx) : null;
    }

    // ...
```
上面提到的```publishBinderService(String, IBinder)```方法告诉了我们，UsageStatsService对应的名称是**Context.USAGE_STATS_SERVICE**。搜索这个名称，发现在SystemServiceRegistry中有一个静态代码块。正是这个代码块生成了各个系统服务对应的Fetcher。
```Java
// android.app.SystemServiceRegistry

    // ...

    static {
        // ...

        registerService(Context.NETWORK_SCORE_SERVICE, NetworkScoreManager.class,
                new CachedServiceFetcher<NetworkScoreManager>() {
           @Override
           public NetworkScoreManager createService(ContextImpl ctx) {
                return new NetworkScoreManager(ctx);
           }});
   
        registerService(Context.USAGE_STATS_SERVICE, UsageStatsManager.class,
                new CachedServiceFetcher<UsageStatsManager>() {
            @Override
            public UsageStatsManager createService(ContextImpl ctx) {
                IBinder iBinder = ServiceManager.getService(Context.USAGE_STATS_SERVICE);
                IUsageStatsManager service = IUsageStatsManager.Stub.asInterface(iBinder);
                return new UsageStatsManager(ctx.getOuterContext(), service);
            }});

        // ...
    }

    // ...

    private static <T> void registerService(String serviceName, Class<T> serviceClass, ServiceFetcher<T> serviceFetcher) {
        // ...
        SYSTEM_SERVICE_FETCHERS.put(serviceName, serviceFetcher);
    }

    // ...
```
其中UsageStatsService对应的Fetcher中，Proxy对象作为构造函数参数传入了UsageStatsManager对象中，并作为它的成员变量。到这里我们就找到了Proxy对象的位置。

## 3. UsageStatsService和UsageStatsManager分别做了什么

### 3.1 UsageStatsService
我们知道UsageStatsService是一个系统服务，它是有SystemServer启动的：
```Java
// com.android.server.SystemServer
    public static void main(String[] args) {
        new SystemServer().run();
    }

    private void run() {
        // ...

        try {
            // ...
            startCoreServices();
            // ...
        } catch (Throwable ex) {
            // ...
        } finally {
            // ...
        }

        // ...
    }

    private void startCoreServices() {
        // ...

        mSystemServiceManager.startService(UsageStatsService.class);
        // ...
    }
```
继续看SystemServiceManager：
```Java
// com.android.server.SystemServiceManager
    public <T extends SystemService> T startService(Class<T> serviceClass) {
        // ...
        try {
            Constructor<T> constructor = serviceClass.getConstructor(Context.class);
            service = constructor.newInstance(mContext);
        } // ...

        // ...
        try {
            service.onStart();
        } // ...

        // ...
    }
```
我们发现，SystemServiceManager通过反射实例化了UsageStatsService，并且调用了onStart()方法，接上了我们在第1节的起点。那么onStart()方法究竟做了什么呢？
```Java
// com.android.server.usage.UsageStatsService
	
	// ...

    public UsageStatsService(Context context) {
        super(context);
    }

    @Override
    public void onStart() {
    	// 这个服务用来检查调用本服务的进程是否具有访问UsageStats的权限
        mAppOps = (AppOpsManager) getContext().getSystemService(Context.APP_OPS_SERVICE);

        // 在支持Multi-user的设备中，获取所有用户的信息
        // 每个用户对应的UsageStats都保存在以用户id命名的文件夹中，
        // 当某一个用户被删除时，需要删除它对应的UsageStats文件夹
        mUserManager = (UserManager) getContext().getSystemService(Context.USER_SERVICE);


        mPackageManager = getContext().getPackageManager();
        mHandler = new H(BackgroundThread.get().getLooper());

        // 创建文件夹来保存UsageStats
        File systemDataDir = new File(Environment.getDataDirectory(), "system");
        mUsageStatsDir = new File(systemDataDir, "usagestats");
        mUsageStatsDir.mkdirs();
        if (!mUsageStatsDir.exists()) {
            throw new IllegalStateException("Usage stats directory does not exist: "
                    + mUsageStatsDir.getAbsolutePath());
        }

        // 与上述获取UserManager如出一辙，接收用户删除的广播
        IntentFilter filter = new IntentFilter(Intent.ACTION_USER_REMOVED);
        filter.addAction(Intent.ACTION_USER_STARTED);
        getContext().registerReceiverAsUser(new UserActionsReceiver(), UserHandle.ALL, filter,
                null, mHandler);

        // 接收新应用安装、修改、卸载的广播
        IntentFilter packageFilter = new IntentFilter();
        packageFilter.addAction(Intent.ACTION_PACKAGE_ADDED);
        packageFilter.addAction(Intent.ACTION_PACKAGE_CHANGED);
        packageFilter.addAction(Intent.ACTION_PACKAGE_REMOVED);
        packageFilter.addDataScheme("package");

        getContext().registerReceiverAsUser(new PackageReceiver(), UserHandle.ALL, packageFilter,
                null, mHandler);

        // 检查电池配置，是否允许自动进入IDLE模式
        // 如果是，则监听电池状态变化
        mAppIdleEnabled = getContext().getResources().getBoolean(
                com.android.internal.R.bool.config_enableAutoPowerModes);
        if (mAppIdleEnabled) {
            IntentFilter deviceStates = new IntentFilter(BatteryManager.ACTION_CHARGING);
            deviceStates.addAction(BatteryManager.ACTION_DISCHARGING);
            deviceStates.addAction(PowerManager.ACTION_DEVICE_IDLE_MODE_CHANGED);
            getContext().registerReceiver(new DeviceStateReceiver(), deviceStates);
        }

        // 如上述获取UserManager时所说，这里删除已删除的用户的UsageStats文件夹
        synchronized (mLock) {
            cleanUpRemovedUsersLocked();
            mAppIdleHistory = new AppIdleHistory(SystemClock.elapsedRealtime());
        }

        mRealTimeSnapshot = SystemClock.elapsedRealtime();
        mSystemTimeSnapshot = System.currentTimeMillis();

        // 发布一个只有system_server进程（UsageStatsService也在这个进程）能访问的Service
        // ActivityManagerService将使用这个Service来记录UsageStats
		// 记录都会被保存到上述创建的文件夹中
        publishLocalService(UsageStatsManagerInternal.class, new LocalService());

        // 向ServiceManager发布Stub对象
        publishBinderService(Context.USAGE_STATS_SERVICE, new BinderService());
    }

    // ...
```	
从上面的代码注释中，我们弄清楚了UsageStatsService在启动时究竟干了些什么。那LocalService是怎么工作的？BinderService又是怎么工作的？
下面来分析一下**LocalService**将UsageStats保存到文件中的过程：
```Java
// com.android.server.usage.UsageStatsService.LocalService
	
	// ...
	public void reportEvent(ComponentName component, int userId, int eventType) {
		// ...
		mHandler.obtainMessage(MSG_REPORT_EVENT, userId, 0, event).sendToTarget;
	}
	
	// ...
```	
通过上面onStart()方法的分析可以知道mHandler就是**H**的实例
```Java
// com.android.server.usage.UsageStatsService.H

	// ..
	public void handleMessage(Message msg) {
		switch (msg.what) {
			case MSG_REPORT_EVENT:
				reportEvent((UsageEvents.Event) msg.obj, msg.arg1);
				break;
				
			// ...
		}
	}
	
	// ...
```	
再看```reportEvent(UsageEvents.Event, int)```方法：
```Java
// com.android.server.usage.UsageStatsService
    
	// ...
	void reportEvent(UsageEvents.Event event, int userId) {
		synchronized (mLock) {
			// ...
			
			// 获取UserUsageStatsService的实例
			final UserUsageStatsService service = getUserDataAndInitializeIfNeededLocked(userId, timeNow);
			// ...
			service.reportEvent(event);
			// ...
		}
	}
	
	// ...
	private UserUsageStatsService getUserDataAndInitializeIfNeededLocked(int userId,
			long currentTimeMillis) {
		UserUsageStatsService service = mUserState.get(userId);
		if (service == null) {
			// UsageStatsService实现了StatsUpdatedListener接口
			service = new UserUsageStatsService(getContext(), userId,
					new File(mUsageStatsDir, Integer.toString(userId)), this);
			service.init(currentTimeMillis);
			mUserState.put(userId, service);
		}
		return service;
	}
	
	// ...
```	
继续分析UserUsageStatsService：
```Java
// com.android.server.usage.UserUsageStatsService
	// ...
	UserUsageStatsService(Context context, int userId, File usageStatsDir, StatsUpdatedListener listener) {
		// ...
		mListener = listener;
		// ...
	}
	
	// ...
	// 查看reportEvent(UsageEvents.Event)方法
	void reportEvent(UsageEvents.Event event) {
		// ...
		notifyStatsChanged();
	}
	
	private void notifyStatsChanged() {
		// ...
		mListener.onStatsUpdated();
		// ...
	}
```
可以知道UserUsageStatsService实际上是回调了UsageStatsService的onStatsUpdated方法：
```Java
// com.android.server.usage.UsageStatsService
    // ...
	public void onStatsUpdated() {
		mHandler.sendEmptyMessageDelayed(MSG_FLUSH_TO_DISK, FLUSH_INTERVAL);
	}
	// ...
```
很显然在回调接口的onStatsUpdated方法中，通过Handler执行了将UsageStats写入磁盘的工作。同样地，BinderService就是通过UserUsageStatsService，从磁盘中将特定的UsageStats读取出来。

### 3.2 UsageStatsManager
通过代码很容易发现，UsageStatsManager的所有方法都是通过proxy来完成的。而真正完成这些工作的是Stub实例。来看一下Android API的描述：
```Java
boolean isAppInactive(String packageName)
```
> Returns whether the specified app is currently considered inactive.

```Java
Map<String, UsageStats> queryAndAggregateUsageStats(long beginTime, long endTime)
```
> A convenience method that queries for all stats in the given range (using the best interval for that range), merges the resulting data, and keys it by package name.

```Java
List<ConfigurationStats> queryConfigurations(int intervalType, long beginTime, long endTime)
```
> Gets the hardware configurations the device was in for the given time range, aggregated by the specified interval.

```Java
UsageEvents queryEvents(long beginTime, long endTime)
```
> Query for events in the given time range.

```Java
List<UsageStats> queryUsageStats(int intervalType, long beginTime, long endTime)
```
> Gets application usage stats for the given time range, aggregated by the specified interval.

## 4. 这个服务要怎么用？
```Java
UsageStatsManager usageStatsManager = (UsageStatsManager) getSystemService(Context.USAGE_STATS_SERVICE);
boolean isAppInactive = usageStatsManager.isAppInactive("com.android.email");
Log.e("isAppInactive", String.valueOf(isAppInactive));

long endTime = System.currentTimeMillis();
long beginTime = endTime - 1000 * 60 * 60 * 24 * 100;
List<UsageStats> usageStatsList = usageStatsManager.queryUsageStats(UsageStatsManager.INTERVAL_BEST, beginTime, endTime);
for (UsageStats stats : usageStatsList) {
    Log.e("UsageStats", stats.toString());
}
	
List<ConfigurationStats> configurationStatsList = usageStatsManager.queryConfigurations(UsageStatsManager.INTERVAL_BEST, beginTime, endTime);
for (ConfigurationStats stats : configurationStatsList) {
    Log.e("ConfigurationStats", stats.toString());
}

Map<String, UsageStats> usageStatsMap = usageStatsManager.queryAndAggregateUsageStats(beginTime, endTime);
for (Map.Entry<String ,UsageStats> entry : usageStatsMap.entrySet()) {
    Log.e("UsageStatsMap", entry.getKey() + ", " + entry.getValue().toString());
}

UsageEvents events = usageStatsManager.queryEvents(beginTime, endTime);
Log.e("UsageEvents", events.toString());
```

这个Demo需要申请权限：
**<uses-permission android:name="android.permission.PACKAGE_USAGE_STATS" />**
并且需要在**“设置->安全->Apps with usage access”**中开启这个Demo的访问权限。

	// Log
    E/isAppInactive: false
    E/UsageStats: android.app.usage.UsageStats@55f35be
    E/UsageStats: android.app.usage.UsageStats@addf61f
    E/UsageStats: android.app.usage.UsageStats@c796d6c
    E/UsageStats: android.app.usage.UsageStats@c92af35
    E/UsageStats: android.app.usage.UsageStats@3d4efca
    E/UsageStats: android.app.usage.UsageStats@2f5d53b
    E/UsageStats: android.app.usage.UsageStats@45f458
    E/UsageStats: android.app.usage.UsageStats@24c09b1
    E/UsageStats: android.app.usage.UsageStats@53a3e96
    E/UsageStats: android.app.usage.UsageStats@6e28a17
    E/UsageStats: android.app.usage.UsageStats@951fe04
    E/UsageStats: android.app.usage.UsageStats@e668fed
    E/UsageStats: android.app.usage.UsageStats@fd3ae22
    E/UsageStats: android.app.usage.UsageStats@c7bb0b3
    E/UsageStats: android.app.usage.UsageStats@df2f670
    E/UsageStats: android.app.usage.UsageStats@2293de9
    E/UsageStats: android.app.usage.UsageStats@7a28a6e
    E/UsageStats: android.app.usage.UsageStats@576a50f
    E/UsageStats: android.app.usage.UsageStats@269099c
    E/UsageStats: android.app.usage.UsageStats@24ecfa5
    E/UsageStats: android.app.usage.UsageStats@d70df7a
    E/UsageStats: android.app.usage.UsageStats@f82832b
    E/UsageStats: android.app.usage.UsageStats@ccb2388
    E/UsageStats: android.app.usage.UsageStats@a81c121
    E/UsageStats: android.app.usage.UsageStats@29d7946
    E/UsageStats: android.app.usage.UsageStats@a242707
    E/UsageStats: android.app.usage.UsageStats@bb2f034
    E/UsageStats: android.app.usage.UsageStats@c984e5d
    E/UsageStatsMap: com.mediatek.gba, android.app.usage.UsageStats@da7e3d2
    E/UsageStatsMap: com.mediatek.ims, android.app.usage.UsageStats@e522ca3
    E/UsageStatsMap: com.google.android.ext.services, android.app.usage.UsageStats@ba8dba0
    E/UsageStatsMap: com.android.providers.telephony, android.app.usage.UsageStats@7907359
    E/UsageStatsMap: com.google.android.googlequicksearchbox, android.app.usage.UsageStats@b7c6b1e
    E/UsageStatsMap: com.android.providers.calendar, android.app.usage.UsageStats@3d0efff
    E/UsageStatsMap: com.android.providers.media, android.app.usage.UsageStats@75011cc
    E/UsageStatsMap: com.tplink.fota, android.app.usage.UsageStats@24bec15
    E/UsageStatsMap: com.tplink.camera, android.app.usage.UsageStats@9801b2a
    E/UsageStatsMap: com.android.htmlviewer, android.app.usage.UsageStats@4e8d1b
    E/UsageStatsMap: com.android.providers.downloads, android.app.usage.UsageStats@e527eb8
    E/UsageStatsMap: com.tplink.myapplication, android.app.usage.UsageStats@60c3491
    E/UsageStatsMap: com.neffos.settings, android.app.usage.UsageStats@45cbff6
    E/UsageStatsMap: com.mediatek.wfo.impl, android.app.usage.UsageStats@c3edff7
    E/UsageStatsMap: com.android.defcontainer, android.app.usage.UsageStats@f0cce64
    E/UsageStatsMap: com.android.providers.downloads.ui, android.app.usage.UsageStats@4ae88cd
    E/UsageStatsMap: android, android.app.usage.UsageStats@78ce582
    E/UsageStatsMap: com.tplink.filemanager, android.app.usage.UsageStats@9778493
    E/UsageStatsMap: com.android.stk, android.app.usage.UsageStats@efa6cd0
    E/UsageStatsMap: com.android.printspooler, android.app.usage.UsageStats@6a7e4c9
    E/UsageStatsMap: com.cyanogenmod.trebuchet, android.app.usage.UsageStats@9a7d7ce
    E/UsageStatsMap: com.google.android.gms, android.app.usage.UsageStats@78bd6ef
    E/UsageStatsMap: com.google.android.gsf, android.app.usage.UsageStats@de185fc
    E/UsageStatsMap: com.google.android.partnersetup, android.app.usage.UsageStats@cc10485
    E/UsageStatsMap: com.tplink.provider.stat, android.app.usage.UsageStats@16da2da
    E/UsageStatsMap: com.android.settings, android.app.usage.UsageStats@1e8f30b
    E/UsageStatsMap: com.android.phone, android.app.usage.UsageStats@fbf05e8
    E/UsageStatsMap: com.android.systemui, android.app.usage.UsageStats@1926401
    E/UsageEvents: android.app.usage.UsageEvents@f9312a6