# 全局变量
* int* 32个寄存器的值 （一共开34个）
* int low，high寄存器的值（分别对应32，33）
* char* 数据数组
* vector<string>* 代码存储（动态内存，用完即删）
* map<string,int> rn_to_rp 寄存器名称
* vector<int,Function> op_to_func  int（op）映射到函数
* map<string,int> label到序号
* map<int,int> la_to_r  label序号到实际对应的行数
* map<int,Function> v0_to_func  v0的值到对应函数的映射
* int nxt 下一条指令存放的位置
# 指令类 ins
### 成员
* int op 操作类型+功能
* int rs 第一个操作数的寄存器地址
* int rt 第二个操作数的寄存器地址（当不存在的时候默认为-1）
* int rd 结果寄存器地址（-1代表low和high）
* ll sc 位移量/立即数/label序号
### 函数
* 构造（string）
* 构造（const ins&）//隐式调用，不写
# 管控类 基类 regulator
### 成员
* ins 指令 
* int 已经执行到哪一步 1-5
### 函数
* 构造函数（ins）储存指令，int初始化为0
* stage（） return int
* 虚函数 console（）= 0；//调用完之后才变成当前阶段
* is_controlor() = 0;
## 派生类calculator：public regulator
执行1235
### 成员
* Function 函数指针
* bool 是否为unsigned运算 //不需要
* int 数据A 
* int 数据B （可以是立即数）
* pair<int,int> 数据C（存放结果）如果只有一个有用那么取first
### 函数：
* bool 数据准备（）存在data hazard，return false，否则把寄存器的状态记为待修改，准备数据，return true；
* 计算（ll，ll）（根据bool把数据强转后代入Functional的函数，返回值存入ll） //不需要强转，计算方式都一样的，最后二进制也一样，只是解释方式不一样而已
* 数据写回（）根据地址把ll写入寄存器，地址为-1就特判一下，然后把寄存器的状态改为已修改
* int console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）-1代表第四阶段没有被占用
* is_controlor() false
## 派生类 imm
执行15
### 成员
不需要额外的成员
### 函数
* 数据写回（） sc写回到寄存器的地址
* console（）
* is_control（） false
## 派生类 controlor
执行1235
### 成员
* function 函数指针
* int 数据A
* int 数据B
* bool 结果 = first
### 函数
* 数据准备（）存在data hazard，return false，否则准备数据，然后根据op修正，return true；
* 计算（ll，ll）若是无条件转移，那么一定是true（修正为0）
* bool console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）
* is_controlor() true
## 派生类 load
执行12345
* int 数据存放首地址
* int 长度
* int 计算结果暂存
* int 寄存器地址
### 函数
* 构造（ins）计算长度
* 数据准备（）存在data hazard，return false，否则寄存器的状态记为待修改，准备数据，return true；
* 计算（int，int）修改数据存放的首地址/  计算结果暂存（长度为0）
* 读内存 （长度不为0）存在structure hazard，return false，把该长度内存的值读进来暂存
* 数据写回（）根据地址把结果写入寄存器，然后把寄存器的状态改为已修改
* bool console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）
* is_controlor() false
## 派生类 store
执行1234 ？？ throw
* int 数据存放首地址
* int 长度
* int 计算结果暂存
* int 寄存器地址
### 函数
* 构造（ins）计算长度
* 数据准备（）存在data hazard，return false，否则寄存器的状态记为待修改，准备数据，return true；
* 计算（int，int）修改数据在内存中存放的首地址
* 写内存 存在structure hazard，return false，否则按长度写进去
* bool console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）
* is_controlor() false
## 派生类 mover
执行125
### 成员
（基类寄存器B的地址为-1代表为立即数）
* int 寄存器B数值
### 函数
* 数据准备（） 存在data hazard，return false，否则寄存器的状态记为待修改，准备数据，return true；
* 数据写回（）根据地址把结果写入寄存器，然后把寄存器的状态改为已修改
* bool console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）
* is_controlor() false
## 派生类 nop
什么都不要做
### 成员
什么也没有
### 函数
* bool console（）返回是否调用成功，调用成功则阶段++ （调用后看起来是2，5为structure hazard）
* is_controlor() false
## 派生类 syscall
### 成员
* string 用于暂存string
### 函数
待定
# 流水线实现 pipelining
## 实现思路
deque实现，里面存储应该执行的代码，一个做完5步之后就出队，不被占用 && deque为空或最后一个不是条件control，是就入队（对应第一步）。
先解除占用，然后每次从前到后扫描，一旦出现hazard就中断扫描。
扫描到可用，就调用自身控制台函数。
## 成员
* deque<regulator*> 用于存储指令
* bool mem_occupied 内存是否被占用 用于structre hazard
* bool* reg_occupied 这个寄存器的数据是否待修改 用于data hazard
* bool control_hazard 不为空且最后一个为条件control则为true，用于control hazard
## 函数
* 扫描函数（）先把内存置为不被占用，然后开始扫描，对每一个调用console（）如果调用前处于4，那么内存修改为被占用（暂时不考虑4没有执行），一旦console返回值为false就终止扫描，如果调用后为6，那么出队，如果is_controle==0r或队列为空，就把bool改为false，然后根据三个的情况看能否入队，能就入队不能就终止,若入队的是controlor则改control_hazard为true。
# 其他函数
* to_int(string&，int pos) 读出一个立即数 
* pair<int,int> 各类计算函数（ll，ll）发现有无符号不影响计算（都是相加）
* 各类控制台函数
* init函数来初始化map
* 寄存器状态修改（int，bool）
# 文件读写
## 要完成的任务
由一个数据label可以知道数据存放的位置，由一个代码label能知道代码存放地点，string全部转换成ins类存在vector里
