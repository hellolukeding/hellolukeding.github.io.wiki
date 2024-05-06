# 【微前端】qiankun 源码解析

```bash
|_src
 |_ _tests              # 单元测试
 |_ addons
 |_ sandbox             # 沙箱
 api.ts                 # 暴露出的API
 effects.ts
 error.ts
 errorHandler.ts
 globalState.ts         # 组件间通信的方式
 index.ts               #
 interfaces.ts          # 类型声明
 loader.ts              # 加载微应用核心 loadApp
 prefetch.ts            # 预加载
 utils.ts               #
 version.ts             #
```

## registerMicroApps

```ts
export function registerMicroApps<T extends ObjectType>(
  apps: Array<RegistrableApp<T>>,
  lifeCycles?: FrameworkLifeCycles<T>
) {
  // Each app only needs to be registered once
  // 过滤 已注册的 app 不再注册
  const unregisteredApps = apps.filter(
    (app) => !microApps.some((registeredApp) => registeredApp.name === app.name)
  );

  microApps = [...microApps, ...unregisteredApps];

  unregisteredApps.forEach((app) => {
    const { name, activeRule, loader = noop, props, ...appConfig } = app;

    // 来自于single spa
    // 注册应用
    registerApplication({
      name,
      app: async () => {
        loader(true);
        await frameworkStartedDefer.promise;
        // !loadApp
        const { mount, ...otherMicroAppConfigs } = (
          await loadApp(
            { name, props, ...appConfig },
            frameworkConfiguration,
            lifeCycles
          )
        )();

        return {
          mount: [
            async () => loader(true),
            ...toArray(mount),
            async () => loader(false),
          ],
          ...otherMicroAppConfigs,
        };
      },
      activeWhen: activeRule,
      customProps: props,
    });
  });
}
```
