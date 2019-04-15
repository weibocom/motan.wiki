如果在使用中遇到问题，欢迎[提交Issue](https://github.com/weibocom/motan/issues)与我们交流。

#### Motan是否能够支撑高并发、大规模集群场景？
可以，Motan作为微博的核心基础组件，已经支撑了微博底层平台数千台机器的远程调用需求。性能测试的结果请参考[这里](zh_userguide#性能测试)。

#### Motan支持异步调用吗？如何实现？
Motan的请求在传输层面都是异步调用的，不需要额外配置。

#### 开源版Motan与微博内部的版本功能一样吗？
微博内部基于开源版 Motan 扩展了内部相关组件，例如注册中心使用微博自研的 Vintage。

#### Motan支持php调用吗？
Motan 本身支持 php 的 YAR 协议调用，见 motan-extension下的motan-protocol-yar模块；另外当前微博内部基于 Motan RPC 自研了微博跨语言服务化解决方案 [Weibo-Mesh](https://github.com/weibocom/motan-go/wiki/zh_overview)，目前已经开源，欢迎关注。

#### 我在使用Motan的过程中发现日志里有错误，如何解决？
请参考 [错误码及异常日志说明](zh_errorcode)，或者[提交Issue](https://github.com/weibocom/motan/issues)与我们交流。