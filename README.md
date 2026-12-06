# 论文模板编译说明

在本仓库根目录（`latex/`）打开终端，使用 XeLaTeX 编译 `main_r1.tex`：

```sh
mkdir -p build/data
xelatex -halt-on-error -file-line-error -output-directory=build main_r1.tex &&
xelatex -halt-on-error -file-line-error -output-directory=build main_r1.tex &&
xdg-open build/main_r1.pdf
```

第二次编译用于更新目录和交叉引用。

编译后的论文位于 `build/main_r1.pdf`，即 `latex/build/main_r1.pdf`。
