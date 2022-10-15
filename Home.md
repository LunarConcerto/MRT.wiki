# 欢迎来到MRT使用手册，该页面将引导你开始使用本程序。

### 1.选择文件路径

  点击左上角工具栏的"文件"，弹出"打开..."按钮定位到您想进行重命名的文件/文件夹所在的路径.
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img1.png?raw=true" alt="tutorial">
</p>

### 2.选择目标文件/文件夹

  在左侧显示的文件列表中，可选中您需要进行重命名的文件/文件夹。在选中后按鼠标右键弹出上下文菜单中点击"选择"按钮，当看到中间上方的列表中出现了刚刚选择的文件/文件夹的名称，即代表该文件已经加入了将要被重命名的队列中。
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img2.png?raw=true" alt="tutorial">
</p>

``` 
提示 本程序中大部分界面中都可以点击右键弹出与其有关的上下文菜单。 
```

### 3.添加"规则"

  "规则"是本程序的核心运行逻辑，程序靠不同的规则来构建新的文件名。您可以在右侧的空白界面中点击鼠标右键弹出上下文菜单，从而添加一个新的规则。
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img3.png?raw=true"alt="tutorial">
</p>

```
提示 关于“规则”列表中的上下文菜单中选项的一些解释↓
     需要首先明确的是，规则的运行是按顺序的，从第一个开始，直到最后一个结束。
     
    - 追加：在列表最后追加一个新规则。
    - 插入：在选中的规则上方插入一个新规则。
    - 删除：删除选中的规则。
    - 上移：将选中的规则向上移动（与上方规则调换位置，若已是列表中的第一个规则，则无效）。
    - 下移：将选中的规则向下移动（与下方规则调换位置，若已是列表中的最后一个规则，则无效）。
    - 情况：删除当前列表中的所有规则。
```

### 4.选择规则

  在上一步中，点击了"追加"或"插入"按钮后，将会弹出如下的规则选择器窗口。在该窗口中您一般可以看到各种各样的规则，在左侧列表中点选其名称后则可在右侧文本框内看到与其有关的一些描述。（若描述不够清晰，可提出建议等）。
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img4.png?raw=true"alt="tutorial">
</p>

选中需要的规则后，点击"确认"按钮后，你会看到规则面板中已经新增了你选择的规则。

### 5.确认规则

  你可以按照需求通过多种多样的规则来拼接出你需要的新文件名！比如在下图中的案例中，它的作用是为所有队列中的文件/文件夹加上"mrt_"的前缀。
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img5.png?raw=true"alt="tutorial">
</p>

### 6.开始运行

  当你已经定义好你需求的规则时，一切准备就绪，此时点击上方工具类的"运行"菜单，点击"开始运行"，程序会开始构建新的文件名。
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img6.png?raw=true"alt="tutorial">
</p>

### 7.确认结果

  程序在构建完新的文件名后，在实行实际的文件操作之前，会弹出一个结果确认窗口供用户进行二次确认。同时你可以在此时双击任意的"新文件名"栏目中的项目对其值进行修改！
  <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img7.png?raw=true"alt="tutorial">
</p>

确认结果无误后，点击"确认并继续>>>"按钮，程序会实行文件操作。
若点击"<<<清空并返回"按钮，则该次运行终止，结果将被清空，同时不会实行文件操作。

### 8.大功告成！
  完成文件操作后，回到主界面，可以看到左侧的目录展示窗口中已经刷新。同时文件夹已经拥有了它的新名字，我们为"dir1"和"dir2"加上了名为"mrt_"的前缀。
    <p align="center">
  <img src="https://github.com/LunarConcerto/MRT/blob/V1.0.0/img/img8.png?raw=true"alt="tutorial">
</p>

后续还可能更新更多功能，敬请期待...