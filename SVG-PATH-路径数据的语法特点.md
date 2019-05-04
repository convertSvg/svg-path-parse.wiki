![path commands](https://misc.aotu.io/pfan123/svgpath/svgpath2.png)

## SVG PATH 路径数据的语法特点

- 路径数据语法是前缀表示法（命令后跟参数），数据分割唯一允许的小数点是Unicode U + 0046 FULL STOP（“.”）字符
- 空白、逗号的分隔符
- 连续多次使用相同的命令，则可以在后续命令中删除命令字母（“M 100 200 L 200 100 L -100 -200”， “M 100 200 L 200 100 -100 -200”）
- 指令大小写，大写绝对坐标，小写相对坐标
- commands 参数数量 {M: 2, H: 1, V: 1, L: 2, A: 7, C: 6, Q: 4, S: 4, T: 2, Z: 0 }

> 深入阅读

[Path Data](https://www.w3.org/TR/SVG11/paths.html#PathData)

[svgpath](https://github.com/fontello/svgpath)

[CairoSVG](https://github.com/Kozea/CairoSVG)