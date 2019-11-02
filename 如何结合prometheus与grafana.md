
笔者提供生产级容器化结合方式。

# (1).grafana/prometheus容器化

参照工程完成grafana/prometheus的容器化：
https://github.com/hepyu/k8s-app-config/tree/master/product/standard/grafana-prometheus-pro

上述工程包含消息堆积数的grafana的dashboard。

具体实施步骤和相关生产拓扑描述参见文章：
[grafana&prometheus生产级容器化监控-1：生产级容器化](https://mp.weixin.qq.com/s?__biz=Mzg4MDEzMDM4MA==&mid=2247484212&idx=1&sn=a544362016d88465b14897cd5ee5c2c5&chksm=cf78a317f80f2a01cf7636e223dd23cb04c15c3620ccab61972c4c8169d63994e16c3444daa8&token=1057335909&lang=zh_CN#rd)

主要资源位置：

[grafana消息堆积数dashboard](https://github.com/hepyu/k8s-app-config/tree/master/product/standard/grafana-prometheus-pro/grafana/provisioning/dashboards/mq-rocketmq)

[prometheus.yml配置的抓取规则](https://github.com/hepyu/k8s-app-config/blob/master/product/standard/grafana-prometheus-pro/prometheus-mq-rocketmq/prometheus-mq-rocketmq-configmap.yaml)

# (2).RocketmqExporter容器化

具体参见文章：[grafana&prometheus生产级容器化监控-2：监控rocketmq
](https://mp.weixin.qq.com/s?__biz=Mzg4MDEzMDM4MA==&mid=2247484224&idx=1&sn=7d0e5566291aa5d3ea2610682dfe5d9e&chksm=cf78a363f80f2a75f56c792808433eba5c6a3a46e3f5f8bcde2c97f4c5cc8dab95be206de43b&token=1374301315&lang=zh_CN#rd)

# (3).使用注意事项

1.rocketmq-dashboard默认只显示堆积数大于1000的metric项，主要是为了避免显示太多而凌乱，可以自行修改。

2.当你使用broadcast模式发送消息时，消息堆积数是只增不减，因为consumer不会提交offset，所以你会看到这些topic的堆积数会很高，在做报警的时候要考虑过滤这类topic。
