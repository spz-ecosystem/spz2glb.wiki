# 快速开始

5 分钟完成 `spz2glb` 转换与验证。

## 方式一：在线版（推荐轻量场景）

直接打开：

- https://spz-ecosystem.github.io/spz2glb/

说明：
- 浏览器本地 WASM 转换，不上传文件。
- 大文件建议切换本地 CLI。

## 方式二：下载预编译二进制

从 Releases 下载当前版本：

- https://github.com/spz-ecosystem/spz2glb/releases

常见文件名：
- `spz2glb-windows-x64.exe`
- `spz2glb-linux-x64`
- `spz2glb-macos-x64`
- `spz_verify-*`

## 方式三：源码构建

```bash
git clone https://github.com/spz-ecosystem/spz2glb.git
cd spz2glb
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
```

## 最小可用流程

```bash
# 1) 转换
spz2glb input.spz output.glb

# 2) 三层验证
spz_verify all input.spz output.glb
```

## 常用命令

```bash
spz2glb --help
spz_verify --help
```

## 下一步

- [[Usage]]：命令详解
- [[Verification]]：三层验证细节
- [[Batch Processing]]：批处理脚本
- [[Troubleshooting]]：问题排查

---

**最后更新**: 2026-03-30
**版本线**: v2.x
