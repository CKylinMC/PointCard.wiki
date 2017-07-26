本插件使用了非常规的参数输入方式。

## 命令格式

```
/pcgen (<opt>=<value>) (<opt>=<value>) (<opt>=<value>)...
```

本插件支持参数较多，为了简化命令，插件为所有的选项提供了默认值，输入时只需要指定要修改的值即可。选项没有先后顺序，当选项重复时选取最后输入的值，选项不能识别或者不能通过参数检查时丢弃。每个选项都有几个简化写法方便记忆，同时提供命令生成器帮助各位服务器OP快速生成命令（右侧边栏）。

插件支持参数列表：

[命令解析部分的代码](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L601)

### VIP等级

可用参数名：
* vipdengji
* viplevel
* dengji
* levels
* level
* vip
* v


取值：数字0-3（0表示不指定 1-3对应VIP插件等级）

默认：0

### VIP天数

可用参数名
* viptianshu
* tianshu
* vipdays
* tian
* days
* day
* d


取值：数字(0表示不指定)

默认：0

### 点券数量

可用参数名
* dianquan
* dianshu
* points
* point
* dian
* p

取值：数字（0表示不指定）

默认：0

### 金币数量

可用参数名
* money
* qian
* m

取值：数字（0表示不指定）

默认：0

### 留言

> TODO

### 命令

可用参数名
* commands
* mingling
* command
* zhiling
* cmds
* run
* cmd
* c

取值：字符串（命令组名，见cmds.yml）

默认：布林值false 或者使用PointCard自带的空命令（nothingtodo）

### 玩家称号

可用参数名
* chenghao
* touxian
* prefix
* pf

取值：字符串

默认：布林值false 或者使用 英文点号 `.` 表示空

### CDK前缀

可用参数名
* cdkprefix
* front
* f

取值：字符串

默认：空字符串

### 单次生成数量

可用参数名
* shuliang
* numbers
* counts
* number
* count

取值：数字

默认：5

### 广播（类似红包）

可用参数名
* broadcast
* hongbao
* send
* s

取值：任意字符（0 false 空字符串除外）

默认：false

### 可用次数

可用参数名
* remain
* times
* time
* r

取值：数字

默认：-2

解释：

0代表无可用次数
0以上代表多次可用
-2代表单次可用
-1代表单次可用 已经使用

### 有效期

可用参数名
* youxiaoqi
* expire
* guoqi
* daoqi
* e

取值：数字（单位 小时）

默认：24*365（一年）