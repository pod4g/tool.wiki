有一些现成的库，例如[koa-session](https://www.npmjs.com/package/koa-session)

现在一般都是`cluster模式 + 分布式的架构`，所以分布式状态共享是个问题，要么使用`radis`、`memcache`，但是这个成本略高

今天才知道原来还有另外一种session实现方案：放到客户端~~

参考：
1. https://github.com/alsotang/node-lessons/tree/master/lesson16?spm=ata.13261165.0.0.52fd42b3tekTbC
2. https://cnodejs.org/topic/53971784a087f45620ea988a?spm=ata.13261165.0.0.52fd42b3tekTbC