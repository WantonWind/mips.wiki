# mips模拟器架构
## 全局变量
* int* 32个寄存器的值
* int low，high寄存器的值
* char* 数据数组
* vector<string> 代码存储
## 管控类 基类 regulator
* 构造（string）
* 虚函数 控制台（）= 0；
* is_controlor() = 0;
## 派生类calculator：public regulator
### 成员
* string 代码 （可删）
* Functional 函数指针
* bool 是否为unsigned运算
* int 已经执行到哪一步 1-5
* int 数据A存放的寄存器
* int 数据B存放的寄存器（立即数不管）
* int 数据A
* int 数据B
* int 数据C存放的寄存器（-1表示low，high）
* ll 数据C（存放结果）
### 函数：
* 构造（string 代码）
* 数据准备（int， int）
* 计算（）
* 数据写回（）
* is_controlor()
* 控制台（）每次只调用这个函数即可
## 派生类 controlor
### 成员
* string label
* int 数据A存放的寄存器
* int 数据B存放的寄存器（立即数不管）
* int 数据A
* int 数据B
## 派生类 load
* int 数据存放首地址
* int 寄存器地址
* int 偏移量
* int 数据
## 派生类 store
* int 数据存放首地址
* int 寄存器地址
* int 偏移量
* int 数据
## 派生类 mover
* int 寄存器A地址
* int 寄存器B地址 （imm操作归此）
* int 寄存器B数值
## 派生类 nop
* int 剩余周期
## 派生类 syscall
## 流水线实现 pipelining
### 实现思路
deque实现，里面存储应该执行的代码，一个做完5步之后就出队，看为空且最后一个不是条件control，是就入队。
先解除占用，然后每次从前到后扫描，一旦出现hazard就中断扫描。
扫描到可用，就调用自身控制台函数。
### 成员
* deque<regulator*> 用于存储指令
* bool* 这一步是否被占用 用于structre hazard
* bool* 这个寄存器的数据是否被占用 用于data hazard
* bool 为空且最后一个为条件control则为true 用于control hazard
### 函数
* 解除占用（）
* 扫描函数（）
## 其他函数
* int char_to_int（char*，char*） 第二个char*指向下一位
* ll 各类计算函数（int/unsigned，int/unsigned）
