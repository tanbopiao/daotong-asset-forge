# Agent 自装手册 — daotong-asset-forge

## 1. 环境确认

```bash
python3 --version
```

## 2. 安装

```bash
# 工程仓：阅读 README.md 目录结构与用法节；总方案原文在 docs/华夏道统工程化方案原文.md
```

## 3. 验证

```bash
python3 tests/test_evolution.py
```

自检通过即安装成功。

## 4. 首次调用自检

按 README 的快速开始/最小用法跑一遍，输出与 README 预期一致即接入完成。

## 5. 常见问题

- **安装失败**：确认 Python 版本与网络可达；纯标准库实现无需额外系统依赖。
- **自检不过**：先确认在仓库根目录或包已正确安装；再对照 README 的边界说明节。
