------

###### Timeline 资源检查：

[Timeline 资源规范](client/resource/timeline)

![1602747663513](Pictures/p4.png)

会将输出结果写入C:\Users\Administrator\Desktop/TT_ResourceCheckReports/TimelineCheck_Report.txt，这个是timeline资源的检测，timeline的命名规范，轨道重命名问题，轨道不包含clip的问题，Control Track的clip的引用丢失问题，检测有没有挂载effectparent组件。需要把报告和美术讨论修改（建议是让美术修改）

![1602748168380](Pictures/1602748168380.png)

这个是检测timeline资源引用关系错误的问题，是选择需要检测的文件夹，会输出引用错误的资源名和地址，然后需要程序重建timeline

重建step1：

![1602748257970](Pictures/1602748257970.png)

选择对应错误的timeline资源(.playable)，克隆重建一个新的timeline资源，资源名（New+原名），

 重建step2：

![1602748438636](Pictures/1602748438636.png)

选择对应错误的timeline预制体，重建预制体（会新建一个全新的预制体，挂上effectparent 和animator）因为是全新的，哪怕是资源没有错误，和原来的资源一样，git也需要重新上传