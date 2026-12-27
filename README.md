# qx-rules

自用的 Quantumult X 规则仓库：分流列表、重写规则、脚本与图标，供自己的配置引用。

仓库里只有公开的规则与脚本内容，不包含任何节点、订阅地址或证书。

## 资源访问地址

`raw.githubusercontent.com` 在国内经常无法直接访问，配置里统一使用代理前缀：

```
https://gh-proxy.com/https://raw.githubusercontent.com/dilidonglong/qx-rules/main/...
```

- 备用线路：`https://ghproxy.net/https://raw.githubusercontent.com`（整段替换前缀即可）

## 目录结构

```
filter/        分流规则（[filter_remote] 引用）
rewrite/       重写规则（[rewrite_remote] 引用）
scripts/       规则引用的 JS 脚本（含 scripts/upstream/ 内的上游脚本快照）
icons/         策略组图标
```

## 更新

规则由本地脚本从上游拉取、合并后生成，更新流程在本地完成，然后直接 push 到本仓库即可。
