$version=1.0
$mapName=GOODRAGE
$musicAuth=EBIMAYO
$mapAuth=MrZ
$mapDifficulty=LV.?

$songFile=goodrage
$songOffset=-0.14
$tracks=4
$freeSpeed=true

--O-单押  -OO-双押
----X不叠随机单押  ----x叠随机单押  ----LR不叠随机左右手双押
U长押头  A严判长押尾  H松判长押尾
|一个减一半时长  ~一个加一拍  *时长乘  /时长除

====E
……
====S8
循环8遍

!222  设置bpm
:01:23.456  时间标记
@626  设置随机种子，留空真随机

#注释  ;单行多命令分隔符

动画：
[轨道id]操作名,参数1,参数2,...
轨道id可以是数字，A，L，R
操作名可以是（小写=增加/减少，大写=直接改）
    p(2个参数)平移
    r(1个参数)旋转
    s(2个参数)缩放
    d(1个参数)下落速度
参数留空表示不动或者默认
