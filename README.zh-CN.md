# 📊 ComfyUI Excel Loader

[English](README.md) | [简体中文](README.zh-CN.md)

把 Excel `.xlsx` 文件中嵌入的图片和文本直接读取到 ComfyUI。

![ComfyUI Excel Loader 工作流](./Snipaste_2025-11-21_20-10-07.png)

## 简介

ComfyUI Excel Loader 是一个面向批量生成工作流的自定义节点。它可以读取 Excel 某一行中粘贴或插入的图片，并同时返回另一列的文本内容。

与依赖本地文件路径的加载器不同，它会直接从工作簿内部提取图片。因此，表格本身就可以同时管理提示词和参考图，不需要额外维护一组图片路径。

## 功能

- **读取嵌入图片**：通过 `openpyxl-image-loader` 提取 `.xlsx` 单元格中的图片。
- **同一行输出图文**：从可配置的两列返回 ComfyUI `IMAGE` 和 `STRING`。
- **无需管理图片路径**：策划数据和参考图可以直接放在同一份表格里。
- **适合批量处理**：把 `row_index` 连接到递增的 Primitive 节点，即可逐行读取。
- **安全处理空图片**：图片缺失或无法解析时，返回 512×512 的黑色占位图。

## 安装

把仓库克隆到 ComfyUI 的 `custom_nodes` 目录：

```bash
cd /path/to/ComfyUI/custom_nodes
git clone https://github.com/realruian/comfyui-excel-loader.git
```

在 ComfyUI 实际使用的 Python 环境中安装该节点的专属依赖：

```bash
cd comfyui-excel-loader
python -m pip install -r requirements.txt
```

重启 ComfyUI。节点会以 **Excel Embedded Image Loader** 的名称出现在 **Excel** 分类下。

## 使用方法

1. 创建一个 `.xlsx` 工作簿。
2. 在一列填写提示词，例如 `A` 列。
3. 在另一列粘贴或插入图片，例如 `B` 列。
4. 在 ComfyUI 中添加 **Excel Embedded Image Loader**。
5. 填写工作簿的绝对路径，并选择要读取的行和列。

建议让图片完整位于对应单元格边界内，确保 Excel 将它锚定到预期行。

### 输入参数

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `excel_path` | 字符串 | 空 | `.xlsx` 工作簿的绝对路径 |
| `row_index` | 整数 | `2` | 要读取的行号，从 `1` 开始 |
| `image_column` | 字符串 | `B` | 嵌入图片所在列 |
| `text_column` | 字符串 | `A` | 文本所在列 |

### 输出

| 输出 | 类型 | 说明 |
| --- | --- | --- |
| `image` | `IMAGE` | ComfyUI 图片张量；图片缺失时返回黑色占位图 |
| `text` | `STRING` | 转换为字符串的单元格内容；空单元格返回空字符串 |

## 批量处理

把 `row_index` 转换为输入，并连接设置为递增的 Primitive 节点。之后每次排队执行都可以读取下一行，同时复用同一个工作簿和列设置。

## 仓库结构

```text
__init__.py       ComfyUI 节点注册
nodes.py          Excel 读取与图片转换逻辑
requirements.txt 该节点专属的 Python 依赖
```

## 许可证

[MIT](LICENSE)
