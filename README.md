# Notebook

在本地维护 Notebook，通过 GitHub 保存版本，用 Colab 运行。

## 目录

| 路径 | 用途 |
| --- | --- |
| `notebooks/` | 按主题存放 Notebook |
| `common/` | Notebook 共用的 Python 代码 |
| `requirements/` | 各实验的 Python 依赖清单 |

## 在 Colab 打开 Notebook

本地版本可以在 Colab 通过 **文件 → 上传笔记本** 打开，然后选择 **运行时 → 全部运行**。

推送到 `main` 后，可以使用 GitHub 入口。

- [Quant Math（第 1 章为 EWMA）](https://colab.research.google.com/github/nivalume/notebook/blob/main/notebooks/quant/quant_math.ipynb)

1. 将 Notebook 放入 `notebooks/` 下对应的主题目录，提交并推送到 `main`。
2. 将下方链接中的 `PATH.ipynb` 替换为 Notebook 在仓库中的完整相对路径，再把链接加到本节。[Open in Colab 官方仓库](https://github.com/googlecolab/open_in_colab)

   ```text
   https://colab.research.google.com/github/nivalume/notebook/blob/main/PATH.ipynb
   ```

如果 Notebook 用到仓库中的公共代码或依赖清单，在首个单元格中获取仓库文件并安装依赖。[Colab 常见问题](https://research.google.com/colaboratory/faq.html)
