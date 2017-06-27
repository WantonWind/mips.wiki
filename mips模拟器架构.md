# 全局变量
* int* 32个寄存器的值 （一共开34个）
* int low，high寄存器的值（分别对应32，33）
* char* 数据数组
* vector<string> 代码存储
* map<string,int> 寄存器名称
* map<string,pair<Functional,bool>> string映射到函数 bool代表是否为unsigned（对calculator）/第二个数据是否为0（对controlor）
# 管控类 基类 regulator
### 成员
* string 存储代码
* int 已经执行到哪一步 1-5
### 函数
* 构造函数（string）储存代码，int初始化为0
* 虚函数 控制台（）= 0；
* is_controlor() = 0;
## 派生类calculator：public regulator
执行1235
### 成员
* Functional 函数指针
* bool 是否为unsigned运算
* int 数据A存放的寄存器
* int 数据B存放的寄存器
* int 数据A （neg negu 记为0）
* int 数据B
* int 数据C存放的寄存器（-1表示low，high）
* ll 数据C（存放结果）
### 函数：
* 数据准备（） 从string得到Functional，以及bool，从中得出计算结果储存地址，再（从string得到寄存器的地址，然后导出数据/直接to_int()）* 2；
* 计算（ll，ll）（根据bool把数据强转后代入Functional的函数，返回值存入ll）
* 数据写回（）根据地址把ll写入寄存器，地址为-1就特判一下
* 控制台（）每次只调用这个函数即可 4什么都不要做
* is_controlor() false
## 派生类 controlor
执行1（23）5
### 成员
* string label
* int 数据A存放的寄存器 
* int 数据B存放的寄存器（立即数不管）
* int 数据A
* int 数据B
* bool 结果
### 函数
* 数据准备（）（从string得到寄存器的地址，然后导出数据）* 2，由string得到label
## 派生类 load
执行12345
* int 数据存放首地址
* int 偏移量
* int 计算结果暂存
* int 寄存器地址
## 派生类 store
执行12345
* int 数据存放首地址
* int 偏移量
* int 计算结果暂存
* int 寄存器地址
## 派生类 mover
* int 寄存器A地址
* int 寄存器B地址 （imm操作归此）
* int 寄存器B数值
## 派生类 nop
* int 剩余周期
## 派生类 syscall

# 流水线实现 pipelining
## 实现思路
deque实现，里面存储应该执行的代码，一个做完5步之后就出队，看为空且最后一个不是条件control，是就入队（对应第一步）。
先解除占用，然后每次从前到后扫描，一旦出现hazard就中断扫描。
扫描到可用，就调用自身控制台函数。
## 成员
* deque<regulator*> 用于存储指令
* bool* 这一步是否被占用 用于structre hazard
* bool* 这个寄存器的数据是否被占用 用于data hazard
* bool 为空且最后一个为条件control则为true 用于control hazard
## 函数
* 解除占用（）
* 扫描函数（）
# 其他函数
* to_int(string&，int pos) 读出一个立即数 
* ll 各类计算函数（ll，ll）
* init函数来初始化map
