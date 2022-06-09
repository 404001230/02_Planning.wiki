### 曼哈顿距离
![image](https://user-images.githubusercontent.com/62973274/172518390-91d14015-1ab9-4a9c-9a6f-c2e5c6891c43.png)

图1 曼哈顿距离图1中红线代表曼哈顿距离，绿色代表[欧氏距离](https://link.zhihu.com/?target=https%3A//baike.baidu.com/item/%25E6%25AC%25A7%25E6%25B0%258F%25E8%25B7%259D%25E7%25A6%25BB)，也就是[直线距离](https://link.zhihu.com/?target=https%3A//baike.baidu.com/item/%25E7%259B%25B4%25E7%25BA%25BF%25E8%25B7%259D%25E7%25A6%25BB)，而蓝色和黄色代表等价的[曼哈顿](https://link.zhihu.com/?target=https%3A//baike.baidu.com/item/%25E6%259B%25BC%25E5%2593%2588%25E9%25A1%25BF)距离。曼哈顿距离——两点在南北方向上的距离加上在东西方向上的距离， 即

d(i,j)=|xi-xj|+|yi-yj|

### DWA算法
![image](https://user-images.githubusercontent.com/62973274/172518811-0d05b8c7-aa0d-4550-b5a1-6664e70aa4f9.png)

动态窗口方法(Dynamic window Approach，DWA)是一种常用的避障规划方法。

DWA是一种选择速度的方法。DWA结合了机器人的动力学特性，通过在速度空间 [公式] 中采样多组速度，并对该速度空间进行缩减，模拟机器人在这些速度下一小段时间间隔内的运动轨迹，要求：

机器人避开可能发生碰撞的每一个障碍物
机器人在该时间间隔内可以达到这一速度（受限于机器人的动态约束，i.e. 加速度）
机器人可以快速到达目标点
之后通过一个评价函数：

生成轨迹与参考路径的距离(贴合程度)
生成轨迹与参考路径终点的距离
生成轨迹上是否存在障碍物(若有则抛弃这条轨迹)
对这些轨迹评价，在速度空间中搜索最优轨迹所对应的机器人最优控制速度，并通过这一速度来驱动机器人运动。