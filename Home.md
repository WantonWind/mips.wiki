# mips模拟器架构
## 全局变量
* int* 32个寄存器的值
* int low，high寄存器的值
## 管控类 regulator
### 成员
* string 代码
* Functional 函数指针
* int 已经执行到哪一步 1-5
* int 数据A
* int 数据B
* int 数据C存放的寄存器（-1表示low，high）
* ll 数据C（存放结果）
### 函数：
* 构造（string 代码）
* 数据准备（int， int）
* 计算（）
* 数据写回（）
* 控制台（）每次只调用这个函数即可
## 流水线实现 pipelining
### 实现思路
deque实现，里面存储应该执行的代码，一个做完5步之后就出队，看为空且最后一个不是条件control，是就入队。
先解除占用，然后每次从前到后扫描，一旦出现hazard就中断扫描。
扫描到可用，就调用自身控制台函数。
* bool* 这一步是否被占用 用于structre hazard
* bool* 这个寄存器的数据是否被占用 用于data hazard
* bool 为空且最后一个为条件control则为true 用于control hazard
## 函数实现
*char_to_int
