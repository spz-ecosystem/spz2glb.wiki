# spz2glb Wiki

`spz2glb` 是一个 **SPZ → GLB 无损打包转换器**：保留原始 SPZ 压缩流，并写入 `KHR_gaussian_splatting_compression_spz_2` 扩展。

## 当前状态

- 稳定版本线：**v2.x**（具体版本以 [Releases](https://github.com/spz-ecosystem/spz2glb/releases) 与 tag 为准）
- 双端协同：浏览器 WASM 轻量转换 + 本地 CLI 重任务/批处理/深度验证
- 内置三层验证：结构 / 无损 / 解码一致性

## 快速入口

- 仓库：https://github.com/spz-ecosystem/spz2glb
- Releases：https://github.com/spz-ecosystem/spz2glb/releases
- 在线版（WASM）：https://spz-ecosystem.github.io/spz2glb/

## 文档导航

### 入门
- [[Installation]]
- [[Quick Start]]

### 使用
- [[Usage]]
- [[Verification]]
- [[Batch Processing]]

### 技术
- [[SPZ Format]]
- [[GLB Structure]]
- [[Extensions]]
- [[Performance]]
- [[Troubleshooting]]
- [[FAQ]]

### 开发
- [[Building]]
- [[Testing]]
- [[Contributing]]

## 浏览器版说明（WASM）

- 所有转换在本地浏览器内完成，不上传文件到服务器。
- 推荐轻量文件在线转换；超大文件请优先用本地 CLI。
- 前端已接入智能内存策略（设备分档 + 文件预算 + WASM 预分配/显式释放）。
- 默认不启用 WASM64（memory64），原因是 ABI 与跨浏览器一致性优先。

---

**Last Updated**: 2026-03-30
**Version Line**: v2.x
