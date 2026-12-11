# zjmf-security-group

>[!WARNING]
>会出现各种未知的问题，建议不要使用！

为魔方财务(ZJMF)`zjmf_api`代理类型产品的详情页注入安全组Tab，不修改核心代码。

通过`template_after_servicedetailSuspended`钩子输出JS，插入Tab与内容区；请求经`/provision/custom/content`转发到上游DCIM Cloud，复用其安全组增删改查接口。

## 安装

把插件文件放到：

```
public/plugins/addons/ruinexus_security_group/RuinexusSecurityGroupPlugin.php
```

登录后台，在插件管理中安装并启用。访问代理产品详情页即可看到安全组Tab。

## 适用范围

- 产品类型为`zjmf_api`的代理产品
- 上游需为DCIM Cloud类型并已配置安全组
- 兼容默认前台主题及其衍生主题

非代理产品点击该Tab会提示加载失败。

## License

MIT，见`LICENSE`。
