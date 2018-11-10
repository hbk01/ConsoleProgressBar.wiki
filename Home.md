# 如何使用？
### 1.创建对象:
ConsoleProgressBar bar = new ConsoleProgressBar(max);// max为进度条的最大值
### 2.显示出来:
bar.draw(current);// current为当前值
### 3.用其它格式输出:
bar.draw(current, type); // type取值0、1、2。 0为[12/100]，1为[12%]，2为12%。
