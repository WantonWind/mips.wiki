//global variables for later use
* int reg[34];				//place to store register
* char data[1 << 9];			//place to store data
* int dtp; 					//point to data
* int nxt;					//point to next instraction
* int label_num;				//total num of labels
* vector<ins> instraction;	//place to store instraction
* vector<char> buffer;		//used to store temprary byte

* bool mem_occupied;			//mem is occupied
* bool reg_occupied[34];		//reg is occupied
* bool control_hazard;		//control hazard has appeared.

* vector<function<pair<int,int>(ll,ll)>> op_to_func;	//mapping from op to function
* map<string,int> rn_to_rp;			//mapping from name of register to place of register
* map<string,int> lb_to_la;			//mapping from label to int
* map<pair<string,int>,int> in_to_op;			//mapping from name of instraction and num to op;
* map<int,int> la_to_r;				//mapping from label to row of ins
* //map<int,function<int(int,int)>> v0_to_func;			//mapping from v0 to function