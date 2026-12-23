> 本文件是 README 顶部「非官方快照镜像」声明的详细版，记录快照方式、一致性校验与注意事项。

# 非官方快照镜像 · Unofficial snapshot mirror

- **上游仓库 / Upstream**：https://github.com/ingriddaleusag-dotcom/koreplay-plugin-sdk
- **快照时间 / Snapshot**：2026-12-23
- **快照方式**：上游 `main` 分支 tar.gz 快照解包（395 条目 → 295 个常规文件 + 目录），随后在本地重新提交
- **内容一致性**：`sdk/contracts.json`、`sdk/libs/*.jar`、`gradle/plugin/*`、`plugins/{demo,ssh,webpages}`、`dev-host` 均与快照一致，未做任何改动（仅新增本文件）。

## 请注意

1. 本仓库**不含**上游的 git 提交历史。
2. 版权与许可归原作者，见仓库内的 `LICENSE`、`NOTICE` 与上游仓库。
3. 本仓库未包含任何签名私钥或 `keystore.properties`；插件的官方签发仍只能由上游维护者完成。
4. 若需带历史的完整副本：`git clone https://github.com/ingriddaleusag-dotcom/koreplay-plugin-sdk.git`
5. 本镜像仅用于离线保存与安全审计取证，不提供任何形式的担保。
