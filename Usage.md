# 使用方法

本文档描述当前 `spz2glb` / `spz_verify` 的 CLI 用法（v2.x）。

## spz2glb

```bash
spz2glb <input.spz> <output.glb> [options]
```

### 选项

- `--verify`：转换后自动执行三层验证
- `--help`：显示帮助

### 示例

```bash
# 基本转换
spz2glb model.spz model.glb

# 转换后自动验证
spz2glb model.spz model.glb --verify
```

## spz_verify

```bash
spz_verify <command> [args]
```

### 命令

- `layer1 <glb>`：GLB 合同/结构检查（Layer 1）
- `layer2 <spz> <glb>`：载荷提取与字节一致性（Layer 2）
- `layer3 <spz> <glb>`：解码一致性检查（Layer 3）
- `all <spz> <glb>`：执行全部三层
- `verify <spz> <glb>`：`all` 的别名

### 示例

```bash
spz_verify layer1 output.glb
spz_verify layer2 input.spz output.glb
spz_verify layer3 input.spz output.glb
spz_verify all input.spz output.glb
```

## 推荐流程

```bash
# 1) 转换
spz2glb input.spz output.glb

# 2) 完整验证
spz_verify all input.spz output.glb
```

## 浏览器 WASM 使用边界

- 浏览器模式适合轻量转换与快速验证。
- 超大文件、批处理、严格审查建议使用本地 CLI。

---

**最后更新**: 2026-03-30
**版本线**: v2.x
