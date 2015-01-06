API说明
========

## 主函数

### main_fitting.m

从`match/`中读取配对的`.f0_ascii`和`.lab`文件，生成曲线拟合结果在`figure/`中。


## 主要函数

### match.sh

原始数据中不是所有的`.f0_ascii`文件都有对应的`.lab`文件  
这个脚本用来筛出配对的数据在`match/`中，并生成不配对的列表在`missing.txt`

### exact_match.m

输入一段基频向量，取其中最长的连续段。

### linearfit.m

输入一段向量，做线性拟合。

使用`find_outlier`做了野点去除。

返回拟合直线的解析式和相关性。

### parafit.m

输入一段基频向量，使用`exact_match`取出其中最长的连续段。
拟合方式为先求导数，使用`linearfit`做导数的线性拟合(最小二乘)。  
得到2次项系数后，减掉2次项，再使用`linearfit`做一次线性拟合。

返回连续段位置，拟合的结果，两次的线性相关度。

### parafit2.m

类似上一函数，  
输入一段基频向量，使用`exact_match`取出其中最长的连续段。
拟合方式为直接做抛物线拟合。

返回连续段位置，拟合的结果。

### find_outlier.m

查找野点的函数

输入一段向量，找出偏离非野点平均值的点

只能从两端去除野点。

### fourier_fit.m

利用滤波手段得到句调曲线的函数。

输入整句的基频曲线，仅取`1/时长Hz`附近为带宽，合成出句调曲线。

## 其他函数

* gen_derivative.m: 计算向量阶差，只有连续的部分会计算。
* gen_grid.m: 输入一些点，在这些点画出垂直的切割线。
* gen_points.m: 描点用。输入哪些点就描出哪些点。
* fit_axis.m: 按输入的向量调整图像坐标。
* paper_settings.m: 纸张设定，用来调整输出的图片大小。
* lab_format_parser.m: 读`.lab`文件的工具
* pinyin_parser.m: parse汉语拼音的工具，返回声母，韵母，声调什么的。
* find_inlier.m: 查找非野点的函数。输入一段向量，找出集中在平均值附近的点。未使用。
