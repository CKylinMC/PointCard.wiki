本页面讲述PointCard插件中有关CDK的相关API。插件中包含方便插件自行调用的其他插件API代理函数，那些函数将不会出现在本文档中。

编写时Pointcard版本和日期：2.0.4 - 2017年7月26日

## 使用

本插件API使用方法是：

在顶部添加USE：

```php
use CsNle\PointCard\Main as PC;
```

在onEnable()中添加：

```php
$this->PC = PC::$PC;
```

之后所有的PointCard函数都可以通过`$this->PC->xxx`的方式调用。

## 相关函数

### getCDK($cdk)

获取CDK的信息（文本格式化），用于输出给玩家。所有项目都通过`' | '`分割，项目和项目值可用`': '`分割。

参数：
$cdk - cdk码

返回字符串。

同：命令 /pcget

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L488)

### printCDKmsg($cdk,$p)

用于把getCDK的消息返回给指定玩家。

参数：
$cdk - cdk码
$p - 玩家(Player)

同：命令 /pcget

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L516)

### resetCDK($cdk)

用于强制重置一次性cdk

参数：
$cdk - cdk码

返回：若cdk存在则返回true，否则返回false

同：命令 /pcreset

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L724)

### closeCDK($cdk)

用于强制关闭一次性cdk

参数：
$cdk - cdk码

返回：若cdk存在则返回true，否则返回false

同：命令 /pcclose

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L737)

### hasUsed($pn,$cdk)

判断玩家是否使用过指定cdk

参数：
$pn - 玩家名
$cdk - cdk码

返回：若玩家使用过则返回true，否则返回false
[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L859)

### getUsedPlayers($cdk)

获取使用过指定cdk的玩家列表

参数：
$cdk - cdk码

返回：数组。不存在时为空数组。

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L871)

### addUsedPlayer($pn,$cdk)

设置玩家使用过某个cdk

参数：
$pn - 玩家名
$cdk - cdk码

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L877)

### printLOGmsg($cdk,$p)

向指定玩家显示cdk领取情况

参数：
$cdk - cdk码
$p - 玩家(Player)

同：命令 /pclog

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L887)

### genCDKbyAPI($cfg)

向指定玩家显示cdk领取情况

参数：
$cfg - 数组 卡密配置

数组可用参数：

| 参数 | 值类型 | 默认 | 用途             |
| ------ | ------- | ----- | ------------------ |
| front  | string  |       | cdk生成前缀    |
| remain | int     | -2    | 领取次数       |
| count  | int     | 5     | 单次生成个数 |
| level  | int     | 0     | VIP级别          |
| days   | int     | 0     | VIP天数          |
| point  | int     | 0     | 点券             |
| money  | int     | 0     | 金币数量       |
| expire | int     | 8760  | 有效期（小时） |
| prefix | string  |       | 玩家头衔       |
| msg    | boolean | false | 是否广播生成的卡密 |
| cmd    | boolean | false | 包含的命令组 |

返回：字符串 生成的卡密

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L928)

### openCDK($cdk,Player $p)

以玩家身份打开cdk

参数：
$cdk - cdk码
$p - 玩家(Player)

返回：true

[code](https://github.com/Cansll/PointCard/blob/master/src/CsNle/PointCard/Main.php#L960)