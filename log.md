# 开发交流纪要
* [1. 20141208-与张禹交流纪要](#1)
* [2. 20141215-MOOC课题例会纪要](#2)





## <span id="2">20141215-MOOC课题例会纪要</span>

MOOC交流

[edx的部署](https://github.com/xyongcn/code-viewer/blob/master/部署文档.md)

[可以支持外部网页嵌入的例子页面](http://192.168.1.43/courses/BIT/CS101/2014T1/courseware/0b64b532c9f44b2c9c23a87a2b1f8104/048cacc64d7c421590350d19e98bdfc2/)

目前支持：iframe、LTI（Javascript：小的学习程序）

LTI

http://www.imsglobal.org/toolsinteroperability2.cfm

一个专门用于小的学习程序交互的访问接口规范；

在edx中嵌入函数调用关系图：
http://192.168.1.37/lxr/call?v=linux-3.5.4&f=real&a=x86_32&path0=*&path1=

http://code.woboq.org/
https://wiki.mozilla.org/DXR

高峰：
账号的认证问题的处理：

https://piazza.com/class/hrw6f9rv9q077k

piazza

下面的工作：
在github上整理一个完整部署文档，描述可以顺利部署的操作流程；
生成一个edx的虚拟机映像，尝试放http://www.turnkeylinux.org/上，方便别人使用；
写在edx中嵌入第三方链接的方法文档（callgraph, woboq, piazza）；


MOOC交流

[edx的部署](https://github.com/xyongcn/code-viewer/blob/master/部署文档.md)

[可以支持外部网页嵌入的例子页面](http://192.168.1.43/courses/BIT/CS101/2014T1/courseware/0b64b532c9f44b2c9c23a87a2b1f8104/048cacc64d7c421590350d19e98bdfc2/)

目前支持：iframe、LTI（Javascript：小的学习程序）

LTI

http://www.imsglobal.org/toolsinteroperability2.cfm

一个专门用于小的学习程序交互的访问接口规范；

在edx中嵌入函数调用关系图：
http://192.168.1.37/lxr/call?v=linux-3.5.4&f=real&a=x86_32&path0=*&path1=

http://code.woboq.org/
https://wiki.mozilla.org/DXR

高峰：
账号的认证问题的处理：

https://piazza.com/class/hrw6f9rv9q077k

piazza

下面的工作：
在github上整理一个完整部署文档，描述可以顺利部署的操作流程；
生成一个edx的虚拟机映像，尝试放http://www.turnkeylinux.org/上，方便别人使用；
写在edx中嵌入第三方链接的方法文档（callgraph, woboq, piazza）；





## <span id="1">20141208-与张禹交流纪要</span>

https://www.sandbox.edx.org/

下面的工作：
1）搭一个edX的环境；
http://www.ibm.com/developerworks/cn/cloud/library/cl-openedx-softlayer-app/index.html
1.1）提供一台Linux12.04的虚拟机；
2）加一个最简单的xblock，然后尝试与代码浏览服务器（192.168.1.35）的信息传递（链接、web服务）；
2.1）向勇提供代码浏览服务器的访问接口文档；
3）用户账号信息在xblock中的传递和限制；