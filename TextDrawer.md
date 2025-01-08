在文本绘制方面，首先使用`ImageDraw.textbbox()`方法对内容的占据空间进行估计，随后使用网格进行管理。

## 类`TextColumn_labelAndValue`
当前版本中，将标签与对应值视作一列进行考虑，同时使用`horizontal_spacing`与`vertical_spacing`控制横向与纵向间距（特别地，出于对排版美观的考虑，标签Cell横向间距为零），`TextColumn_labelAndValue`结构如下图：

![TextCell_labelAndValue.png](https://github.com/KJH-x/scans_creator/blob/dev/doc/img/TextCell_labelAndValue.png)

## 总体布局
见下图。

![Whole_scan_output.png](https://github.com/KJH-x/scans_creator/blob/dev/doc/img/Whole_scan_output.png)