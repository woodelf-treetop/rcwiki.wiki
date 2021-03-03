## Unity离奇bug

大家把unity奇奇怪怪的bug记录在这里吧，如果是非常重要的，请记在[这里](client/foundation/engine/unity/unity-important-bug)

### 1、在Unity中双击会报错

​		发现时间：2020-09-15

​		周杰电脑上遇到离谱的事儿，unity里只要进行双击，就报错并不能再选中任何文件。在Project下选中文件，无法改名。

​		重装unity数遍，依然有错。

​		报错内容忘了截图，但印象里有个ToolTipsView.cs什么的。

​		最后 ***调整排版*** 为 2 by 3 之后就好了。跟 2 by 3 没直接关系，之后再调整为其他格式排版，也没有再报错了。猜测是拖拽Editor面板，不知怎么就达成了bug的触发条件。这应该是是unity自己的bug。