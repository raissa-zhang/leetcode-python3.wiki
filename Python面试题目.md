Python面试宝典-基础篇-2020.md
https://github.com/jackfrued/Python-Interview-Bible/blob/master/Python%E9%9D%A2%E8%AF%95%E5%AE%9D%E5%85%B8-%E5%9F%BA%E7%A1%80%E7%AF%87-2020.md


# 在Python中如何实现单例模式
单例模式只能让一个类创建一个实例


# 不使用中间变量，交换两个变量a和b的值。

方法一：
a = a ^ b
b = a ^ b
a = a ^ b

方法二：
a, b = b, a



# 写一个删除列表中重复元素的函数，要求去重后元素相对位置保持不变。



## 说说Python中的浅拷贝和深拷贝。


## Python是如何实现内存管理的？

Python提供了自动化的内存管理，也就是说内存空间的分配与释放都是由Python解释器在运行时自动进行的，自动管理内存功能极大的减轻程序员的工作负担，也能够帮助程序员在一定程度上解决内存泄露的问题。以CPython解释器为例，它的内存管理有三个关键点：引用计数、标记清理、分代收集。




说一下Python中变量的作用域。






