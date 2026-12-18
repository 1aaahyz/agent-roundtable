# Changelog

## [0.1.1] - 2026-12-18

### Fixed
- **B1** 暂停中的 Run 不再被复活为 succeeded（orchestrator 三处状态检查统一为 `status !== "running"`）
- **B4** artifact_submit 审批按记录的 artifactId 定位产物（不再取任务第一个产物）
- **B5** webhook 签名比较改为 `crypto.timingSafeEqual`（防时序旁路）
- **B6** webhook 回调入口拒绝已处于终态的 Run（不再写消息 / 新建产物）
- **B8** db.json 解析失败时先备份为 `db.json.corrupt-<时间戳>` 再重建种子数据
- **B9** 生产环境（NODE_ENV=production）缺 AUTH_PASSWORD 时拒绝初始化

### Security
- webhook 签名校验使用常量时间比较
- 终态 Run 的 webhook 回调被拒绝
