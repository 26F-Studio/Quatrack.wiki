# Quatrack beatmap format documentation

Quatrack beatmaps are plain text files. You can make a beatmap with any text editor you like! The extension name is `.qbp` by default (stands for "Quatrack beatmap").

A beatmap file consists of **metadata** and **beatmap data**.

# Metadata

Metadata are just random stuff that aren't a part of the actual gameplay, such as song name, difficulty, artist, mapper, etc. They are at the top of the file. Currently there are these metadata entries, and you can just copy paste these then modify.

## Required metadata:

```
$version=1.0
$mapName=
$musicAuth=
$mapAuth=
$mapDifficulty=
$songFile=
```

## Optional metadata that you can use as needed:

```
$songImage=1.jpg
$songOffset=25ms
$tracks=4
$realTracks=4
$freeSpeed=true
```

## Detailed metadata info

|Key||Default|Description|
|-|-|:-:|-|
|`$version`       | Required | -      | Beatmap format version. Current version is `1.0` |
|`$mapName`       | Required | -      | Song title |
|`$musicAuth`     | Required | -      | Song artist |
|`$mapAuth`       | Required | -      | Mapper |
|`$mapDifficulty` | Required | -      | Difficulty of the map, for display |
|`$songFile`      | Required | -      | Audio file name, with extension name. Only supports wav, mp3, ogg (if Z didn't make a mistake) |
|`$songImage`     | Optional | -      | Background image file name, with extension name. Leave blank to not use a background image |
|`$songOffset`    | Optional | 0      | Music playback offset relative to time 0 of the beatmap. If you do not write a unit, default to `ms` |
|`$tracks`        | Optional | 4      | Tracks used by the map |
|`$realTracks`    | Optional | 4      | Actual number of tracks for the player (take maximum number). You need to provide this if there are animation tracks |
|`$freeSpeed`     | Optional | `true` | Whether the beatmap respects player's note movement speed settings |

# Beatmap data

## Notes

```
---O
--O-
-O--
O---
```
Starting from the basics, this is the most basic beat map.

`O` (upper case letter O as in Oscar) is a single tap, and `-` (half-width minus sign / hyphen) is blank.

The example above represents four notes from left to right, one per beat (quarter note).

Note that beatmaps are read from bottom to top; i.e. what you see in editor correspond with what you see in-game. It's quite intuitive.

## Note duration

```
---O|
--O-|
-O--|
O---|
```
A vertical bar (pipe character) will make the row take half as much time (eighth note). (On the US keyboard, it's on the key above Enter, sharing the same key as the backslash. You type it with shift + that key.)

```
---O||
--O-||
-O--||
O---||
```
Each additional vertical bar divides the time by 2 again. The example above is 16th note.

If you are familiar with [numbered musical notation (Jianpu)](https://en.wikipedia.org/wiki/Numbered_musical_notation), the vertical bar is like the under line in that notation - imagine looking at the beatmap from the side.

```
---O~
--O-~
-O--~
O---~
```
Wavy line (tilde) will make this row take +1 beat. (On the US keyboard, this character is to the left of the number 1 key, sharing the same key as the backtick. Also use shift + that key to type.)

```
---O*2
--O-/2
-O--*4
O---/4
```
Alternatively, you can define time of a row like this. You will need to do this if you need triplets

```
--OO
OO--
--OO
OO--
```
You can position multiple notes within a row. This example has two notes at the same time.

```
A---
----
----
U---
```
This is a 4-beat hold note **with ending judgement** (i.e. you need to release the note on the beat). Imagine it visually.

```
H---
----
----
U---
```
This is a 4-beat hold note **without ending judgement** (i.e. you can hold it past the end). Imagine it visually too.

## Speed change

```
---O|
--O-|
-O--|
O---|
!200
```
A line starting with an exclamation mark means the tempo (BPM) is 200 from here on. Because beatmap is read from bottom to top, putting on the bottom actually means the start of this section.

```
---O|
!+1
--O-|
!+1
-O--|
!+1
O---|
!200
```
Speed changes are written like this. (MrZ: damn that's ugly)

```
---O|;!+1
--O-|;!+1
-O--|;!+1
O---|;!200
```
You can use semicolons to put multiple instructions on the same line, which makes it easier to read.

By the way, just like lines are read bottom to top, instructions within a line are read from right to left.

When you write a beatmap, it's good practice to use semicolon as needed to make the beatmap readable. (saves trouble for future you, or whoever that might need to read/edit this map)


```
!200,4
```
This means "4 beats per measure from here on". In the game, a counter will start to count the beats

```
++++ You can add comments here
----*4
!200,4
```
4 plus signs is a manually placed bar line. If the beat count is not a multiple of 4 (translator's note: maybe actually multiple of whatever you've set), it will throw an error, making it easy to debug whether you have added or missed a beat. Also helps with readability. Like semicolons, it's good practice to put these where appropriate.

You can add comments after a manually placed bar line. For example you can add labels like "end of chorus" or "bar 40"

```
---O|
--O-|
-O--|
O---|;>1:23.54
```
Forced timestamp to indicate time since the beginning of the song. Can be used to skip sections that aren't a whole number of beats, or force a precise timing for a note (not recommended).

```
>+1beat
>-626ms
```
Add an offset of +1 beat (1 beat later) or -626 ms (626 ms earlier).

Units support `ms`, `s`, `beat` or `bar`; `bar` requires you having set a bar length. Leaving out a unit defaults to `beat`.

```
>start
```
A special syntax that set the time to when the scene is entered (equivalent to setting time to 3.6 seconds) (translator's note: [sic] and I think it's -3.6, but I'm not sure). If you need to set track animation ahead of the song, use this syntax.

You need to use a `>0` after this, otherwise the beatmap will desync from the start of the song.

## Random notes

```
----X|
----XX|
----X|
----XX|
```
This is a random 2121 patterm.

The `----` is there to just align things, while also expressing that there are no pre-set notes.

Every `X` on the right represents a "random non-repeating single click". (It throws an error and fails to load when there is no place to place the random note.)

```
----x|
----x|
----x|
----X|
```
These are four single clicks on the same track.

The upper case `X` never repeats notes on the same track, and the lower case `x` always repeats on the same track. (Similarly, it will throw an error if the last row is `----` and this row has no note to repeat.)

```
----x|
----R|
----x|
----L|
```
This is two repeating notes on the left, and then two on the right.

`L` means "a random note on the left-side tracks", and `R` for right side. Similar to `X`, upper case never repeats, and lower case always repeats.

Note that for `L` and `R`, when there are an odd number of tracks, neither will include the middle track.

## Comments

```
#Techmino is fun!
```
This is a comment.

A line starting with `#` is comment, and will not be parsed as beatmap data. You can label sections or explain complex sections with this.

## Set number of notes per row

```
|2
```
Declare that you'd like to write two notes per row.

When you added 10 animation tracks in a 4K beatmap, you can use `|4` so that you don't need to write all 14 notes per row, making your job easier.

Note that you might need to use this in conjunction with `&` (note redirect).

## Track renaming

```
%L2,L1,R1,R2
```
Rename the four tracks to `L2`, `L1`, `R1`, `R2` respectively. (This is also the default for 4K.)

```
%L1,R1,x,x
```
Rename the first two tracks to `L1` and `R1` (which will usually correspond to the two index finger keys for the player), and the other two to nameless tracks (nameless tracks aren't assigned keys, and will also disable the track's touch screen interactions to prevent mis-click. It's recommended that you leave animation tracks unnamed.)

```
%L2 L1 R1 R2,x,x,x
```
Give the first track all 4 keys' names! This will make all 4 keys trigger the first track's notes; can use this to allow multiple fingers to press fast notes.

Note that if one key is assigned to multiple tracks, then pressing the key triggers all the tracks. Use with caution.

## Note redirect

```
---O|
--O-|
-O--|
O---|;&4321
```
Looks like a staircase from left to right? This is actually from right to left!

`&4321` makes tracks 1/2/3/4 point to tracks 4/3/2/1, i.e. mirrored

`&2134` swaps tracks 1/2, and another `&2134` changes it back (this configuration is *relative*, it doesn't "set to" 2134)

```
---O|
--O-|
-O--|
O---|
&1234,4321
```
This is a staircase that randomly goes left to right or right to left.

Providing multiple configurations after `&` will choose one at random, and providing no configuration resets to default.

`&A` shuffles the track redirects randomly.

## Change colors for simultaneous notes

```
^FFFF00,FFC000,FF6000,FF0000
```
Set colors for 2/3/4/5 simultaneous notes to yellow, orange-ish, red-ish, red respectively. (Unless you specify, 6+ simultaneous notes use the same color as 5.)

Not providing colors will reset to default (the one above).

You can choose the colors to work with the background image, which makes the visuals work better.

> Side note: the colors are defined using HEX color codes. Computers define colors using RGB (red, green, blue), with each having a range of 0-255. Hex codes are the three values one after another in hexadecimal. For example, yellow is 255 red, 255 green and 0 blue, which the computer represents as (255, 255, 0), or (FF, FF, 00) in hexadecimal. Put them together as `FFFF00` and it's the color code.
>
> (translator's note: you can also find a color picker, either within some apps you are using like Word or Photoshop, or find one online, which will show you the RGB values and/or color codes of any color you choose.)

## Random seed

```
----X
----*0
OO--
```
If you *really* want a truly random row and don't want the previous row's notes to affect repeating note rules, you can add a zero-time empty row like this.

```
----X;@
----X;@123
```
The first random note here actually has a fixed position (MrZ: but I'm not sure where exactly it is), and the one after is actually random.

`@` sets random seed, which makes the random number generator deterministic. This consistency also extends across beatmaps, provided that the seed is the same.

Providing multiple numbers after the `@`, separated by comma, makes it choose a seed at random. You can try to find a few good random seeds in advance, if you do not want some unfortunate true randomness cause unexpected behavior.

Providing no numbers will make it use system time, i.e. actually random.

## Repetition/Loop

```
====E
---O||
--O-||
-O--||
O---||
====S196
```
This is a 16th note staircase that loops 196 times!

`====` marks repetition sections. `====S` begins the loop, and number after it denotes how many times you want it to loop (defaults to 2). `====E` ends the loop.

```
-OO-||
====E
---O||
====M
--O-||
-O--||
O---||
====S196
```
This is a 16th note staircase that loops 196 times, but the last note is a double!

`====M` is a break point that ends the last loop early and skip to `====E`.

(If you are familiar with sheet music, you might have seen something similar.)

## Set judgement window and accuracy score

```
/set_judge:30ms,50ms,80ms,120ms,160ms
```
Set judgement window. You need to provide 5 window *radius* sizes from highest to lowest accuracy, separated by comma. Unit can be `ms` or `s`, defaults to `ms`.

The example is the default used by the game.

Note that this is not a global property of the beatmap, and it can be changed half way through the song (though it's not recommended to do so).

```
/set_acc_points:101,100,75,0,-100
```
Set accuracy score. You need to provide 5 percentage scores for the 5 judgement windows, separated by comma. The highest number must be >=100, or else it would be impossible to reach 100% accuracy.

This can also be set half way across the song, but also not recommended.

# 轨道动画（轨道参数控制）~~发挥你的想象力，然后被玩家狠狠地打~~

## p position （位置）

```
[1]p,-100,0
```
将一号轨道向左移动100距离

首先是`p`，代表移动轨道，`[1]`代表1号轨，`p`代表操作是“移动”，后面是x和y方向移动的距离（x朝右，y朝下，原点是屏幕中心，默认屏幕范围是-640～640，-360～360）

```
[1]position,,-100
```
将一号轨道向上移动100距离

移动命令可以不写x或者y，默认0

本节标题里的`p`后面的`position`是同义写法，完整单词也许好记一些，写长的也可以用

```
[1]P,0
```
将一号轨道移动到x=0，y为初始高度的位置

大写P代表直接设定绝对位置，不是“移动”，不写默认“初始位置”，也就是开始时的位置（之后会允许改，方便一些）

## r rotate （旋转）

```
[1]r,60
```
顺时针旋转60度（绕底部中心），唯一的参数是顺时针旋转多少度（负的就是逆时针啦），不写默认…报错，你有问题

```
[1]R,60
```
同样，`R`（`r`的大写版本）表示直接指向某个角度，不写参数就是回归原位朝上

## s scale（缩放）

```
[1]s,1.5,1
```
水平拉伸1.5倍，竖直方向1倍（不变）

`s`代表缩放轨道，两个参数不写都默认0（不变），单位是“一个轨道”（也就是默认尺寸为1）

```
[1]S,1.5,1
```
直接设置两个方向的缩放，不写默认1

## d dropspeed（下落速度）

```
[1]d,100
```
下落速度增加100，默认初始是1000，参数必须写

```
[1]D,100
```
设置下落速度为100，不写默认恢复初始

## t transparent（透明度）

```
[1]t,-50
```
透明度减小50%，参数必须写

```
[1]T,30
```
设置透明度为30%，不写默认恢复初始

## a available （可用性）

```
[1]a
```
反转可用性，无参数

```
[1]A,false
```
把轨道可用性设为`false`（不可用），不写默认`true`（可用）

## c color （颜色）

```
[1]C,FF0000
```
把轨道的颜色设为红色，不写默认`E6E6E6`（不瞎眼白）

```
[1]c,800000
```
把轨道的颜色的红色通道增加80（也是十六进制）（草，真的有用吗，反正我为了大小写命令都有就顺便做了）

颜色码前面可以加负号，比如`-FF0000`代表清除红色通道

## n name（名称透明度, Name Alpha）

```
[1]N,100
```
把轨道名称显示的透明度改为100%，不写默认0%（隐藏名称）

## l side（轨道侧线绘制模式, Side Line）

```
[1]L,hide
```
把轨道侧线的显示模式改为`hide`（隐藏）只剩底下一截判定线，不写默认`normal`（正常）

其他参数：`hard`（不再淡出 直接两根实心线），`double`（两边对称延伸 没功能只是方便做特效），`harddouble`（前两个模式合起来）

*因为是在几个模式里切换，故此命令只有大写L的set模式！*

## b baseline（判定线可见性）

跟可用性a命令语法完全一样，只是功能改成开关显示轨道底部的判定线

## 批量操作轨道

```
[1,2,3]s,2
```
将1、2、3号轨同时水平方向拉伸到两倍大！

需要同时操作多个轨道的时候这样就可以方便很多

```
[A]s,2
```
将所有轨道水平方向拉伸到两倍大

`A`代表所有的轨道，`L`和`R`分别代表左右轨道（奇数k不包含正中间）

```
[A]P
[A]R
[A]S
```
将所有轨道移回原位，转至朝上，缩放改回1！

```
[A]P;[A]R;[A]S
```
为了方便，用之前的分号把他们写在同一行里

```
OOOO;[A]r,360
```
一个四押的同时触发一个动画，所有轨道旋转360度！

动画命令太多影响观察，推荐都建议这样排成一行，这样音符就不会被拆开了，方便阅读

# 高级动画曲线

以下列出使用不同动画曲线的“将1号轨道顺时针旋转90度”：

```
[1]<S>R,90
```
瞬间完成，没有动画效果

```
[1]<L,2>R,90
```
在2拍的时间内线性完成动画

时间单位支持`ms`,`s`,`beat`,`bar`，不写默认`beat`

```
[1]<T,1>R,90
```
在1拍的时间内以`曲线y=-cos(x)的[0,π]段`靠近目标位置

时间单位支持`ms`,`s`,`beat`,`bar`，不写默认`beat`

```
[1]<E,2.6>R,90
```
指数靠近目标位置，数字越大越快，凭感觉写一个试试效果就行（

```
[1]<P,1,2>R,90
```
在1拍的时间内以`曲线y=x^2的[0,1]段`靠近目标位置

时间单位同\<L>

指数要求绝对值大于1，1相当于线性，2是平滑启动。负数含义特殊，比如-2就是跟2平滑启动的相反的平滑停止（1和2之间以及超过2的效果不太好描述，自己试）

    全部曲线：
    瞬间：`<S>`
    线性：`<L,持续时间>`
    指数衰减（缓减速）：`<E,衰减速度>`
    幂（缓加速）：`<P,持续时间,指数>`
    正弦（两头缓动）：`<T,持续时间>`

不写高级动画默认就是 `<E,12>`（）

**不写高级动画曲线默认就是`<E,12>`（指数衰减，衰减速度为 12），一个比较自然的快速靠近**

## 音符动画（音符参数控制）

轨道可以随着时间很容易动态调整，但是音符太多了而且没法在时间轴上指定，所以这里使用“执行命令后这条轨道上出现的音符都会附加此动画”的设计

## C （音符颜色, Note Color）

```
(1)C,FF0000
```
将一号轨道上的音符颜色设为红色，不写默认`E6E6E6`（不瞎眼白）

```
(1)C,FF0000,FFFFFF
```
一号轨道上的音符“由红到白”

具体地说，所有音符都是提前2.6秒生成，此时初始为红色，然后随着时间逐渐变色，碰到线的时候完全变白

```
(1)C,FF0000,FF0000,FF0000,FFFFFF
```
一号轨道上的音符“前3/4的时间为红色，最后1/4的时间逐渐变白”

## T （音符透明度, Note Transparent）

```
(1)T,50
```
将一号轨道上的音符的不透明度设为50%，不写默认80%

```
(1)T,100,100,100,0
```
同颜色，一号轨道上的音符“前3/4的时间完全可见，最后1/4的时间逐渐消失”

## X/Y （音符X/Y偏移, Note X/Y Offset）

```
(1)X,-10,10,-10,10,0
```
同样，一号轨道上的音符“左右摇晃着下落直到碰到判定线”

```
(1)Y,-10,10,-10,10,0
```
同样，一号轨道上的音符“上下抽搐着下落直到碰到判定线”

## 注意事项

所有这些音符动画的持续时间段都是：

从音符出现（打击提前2.6秒，暂时不能改）到音符打击的瞬间

掉到判定线以后的位置就持续为最后一个值

ctrl+alt+1/2/3/4/5可以调节谱面播放速度，方便调试动画或者校准偏移什么的

# Command-style syntax

The table below provides equivalent commands for symbols introduced before.

| Symbol | Command | Description |
|-|-|-|
|`!222 !+1 !180,4`    | /bpm:222 /bpm:+1               | Set or adjust tempo; optionally also set time signature and start beat counter |
|`>01:23.456 >+26ms`  | /time:1:2:3.4                  | Timestamp to set exact time or add/subtract offset, support ms/s/beat/bar as offset. >start sets to before the start of the song |
|`++++Quatrackiscool` | /bar_line                      | Manual bar line; confirms beats to be multiple of a bar (and throw error if not); add a comment |
|`@626`               | /rnd_seed                      | Set random seed; provide multiple seeds to choose at random; provide empty to reset |
|`====E`              | /rep_e                         | End loop |
|`====M`              | /rep_m                         | Loop breakpoint (jump to end during last loop) |
|`====S8`             | /rep_s:8                       | Begin loop, loop 8 times |
|`&2143`              | /redirect_note:2143            | Note redirect |
|`%L2,L1,x,R1 R2`     | /rename_track:L2,L1,x,R1 R2    | Track rename, Keys will trigger named tracks; `x` indicates nameless and disables track; space to separate multiple names |
|`^FFFF00,FF0000`     | /set_chord_color:FFFF00,FF0000 | Set simultaneous note color starting from 2 simultaneous notes; past last provided value uses last; leave empty to rest to default |
|`\|4`                | /set_note_need:4               | Set number of notes needed on each row, default to number of tracks |
|**Below don't have symbols**|||
| - | /set_judge:30ms,50ms,80ms,120ms,160ms            | Set judgement window size (radius) from highest to lowest, unit can be `ms`(default) or `s` |
| - | /set_acc_points:101,100,75,0,-100                | Set accuracy score percentage from highest to lowest, highest has to be >=100 |

轨道动画和音符动画的命令式写法：

`/set_track:要调整的轨道id;<动画模式,参数1,参数2,...>操作名,参数1,参数2,...`

`/set_note:该id轨道的音符在这条命令后的属性;操作名,参数1,参数2,...`

# 结束语

你已经学会Quatrack所有的谱面语法了！

以后还会添加各种各样有趣的新音符/动画命令，有什么需要都可以提！

请持续关注本游戏哟！
