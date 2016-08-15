#GitHub
*简介：本人为GitHub小白用户，都说优秀的程序员需要了解GitHub这个牛逼的网站，故想一步步的学习GitHub，既然打算学了，那么自己也要一步步的记录自己的学习过程，不仅可以催促自己，同时也想给想我一样的小白用户提供点资料，共享一下，欢迎拍砖*

##Git
###Git与GitHub的关系
首先，大家都听说过先有蛋还是先有鸡的问题。豪无疑问，蛋鸡规则不适合GitHub与Git，因为肯定是先有Git，随后才有GitHub。不知道大家用过SVN没有，如果用过的话，对于Git可能会有更深的理解。Git与SVN一样都是一种版本控制工具，那么何为版本控制工具呢？

想象这样一种现实的情况：一个团队需要开发一个系统，而这个系统会有多个模块，程序员A开发模块A，程序员B开发模块B,以此类推。终于项目每个人都完成了每个人模块，但是存在着一个问题，大家开发的代码都保存在自己的机子上，大家相互不知道对方开发的代码，怎样集成呢？这个时候就需要这样一种工具，在大家开发的时候，能够将大家的代码保存在一起(*上传至服务器*)，在需要的时候又可以将别人的代码下载过来！这样就又造成一个问题，比方说A提交代码由于bug问题，上传至服务器中导致所有的代码运行时出现问题，那么主管就脑大了！于是版本回退功能就迫切重要(*可以将代码的状态回退至上一个或者某一个指定的版本*)。二者相统一就成就了svn和GitHub(*当然有点小出入，因为GitHub是分布式的，但是目的是一样的*)。

< SVN与GitHub区别：<http://blog.csdn.net/bruce_6/article/details/38299677>

再次进入主题，Git和GitHub的关系。必须明确一点，GitHub是一个网站，而Git是一个工具。但是GitHub与平常的网站不同，它**支持Git**。这可非常重要，因为Git是一个版本控制工具。一个网站支持Git，那基本上也就说明了这个网站属于程序员的网站，属于开源的网站，就会有非常多的想你我这样的程序员往上提交代码，而这些代码大部分还是开源的，可以供感兴趣的人随意下载，也会吸引越来越多的全世界崇尚开源的程序员(**这部分程序员水平比较高**)，这些程序员基于共同兴趣，参与并且维护了大量开源代码或者软件。这当然是一种团队合作，既然团队合作，那么肯定会有交流需求，而这就又使得GitHub慢慢开始支持社交化。总之，他们的关系可以用下面一句话概括：

>Git成就了GitHub,而GitHub则促进了Git的持续发展

###GitHub上Git的使用
Git是一种分布式的版本控制系统，即有图形界面，也有命令行界面，极大的增加了程序员的便利性。

####Git连接GitHub
若要在GitHub上使用Git，那么毫无疑问，必须要使得她们关联起来，还好GitHub注册时，必须填写用户名和邮箱，这个将作为你在GitHub上唯一的凭证。

    git config --global user.name "belivem"
    git config --global user.email "towatd-behind@163.com"

Git连接GitHub的有两种不同的方法，其中一个是http，另一个是SSH, 本文使用SSH连接GitHub:

1.查看本机是否有密钥，进入~/.ssh目录，如下图

<div align=center>
<img src="http://a1.qpic.cn/psb?/V14Ifnin2f6pWC/6l.PMV9u1yMc1X9LmE5WAJN7sJ7tmx4UGFXOESZ8iG4!/b/dHEBAAAAAAAA&bo=DgSkAAAAAAADB4w!&rf=viewer_4" width="450" height="60" alt="check for .ssh/"/>
</div>

2.若没有，那么需要创建公私密钥，创建方法如下图

<div align=center>
<img src="http://a3.qpic.cn/psb?/V14Ifnin2f6pWC/1dUrwDkgxXxmi5cGAhHvX4xQoS*XtI9QRJ15EQM*SIE!/b/dH8BAAAAAAAA&bo=9AOAAgAAAAADAFA!&rf=viewer_4" width="600" height="300" alt="Use ssh-agent"/>
</div>

在创建公私密钥的时候，为了以后多次连接不输入密码，我们采用ssh-agent方式，将ssh的私有密钥添加至ssh-agent中，以后就很方便了，方法：

<div align=center>
<img src="http://a3.qpic.cn/psb?/V14Ifnin2f6pWC/b0r5L7nSC5INZCcyViRCBbXiU14liF6IScq7TmDvsIA!/b/dHABAAAAAAAA&bo=bAU4AgAAAAADAHY!&rf=viewer_4" width="600" height="250" alt="Use ssh-agent"/>
</div>

3.在GitHub上添加你的公钥

最后我们就需要将步骤2中生成的公钥复制至GitHub中，具体方法如下，

打开个人GitHub中的Setting，

<div align=center>
<img src="http://a2.qpic.cn/psb?/V14Ifnin2f6pWC/828xcNd4rJK8yHDhubu*COT7da.jjdJRO6dFqhHtVvc!/b/dG8BAAAAAAAA&bo=PgKYAgAAAAADAIM!&rf=viewer_4" width="200" height="150" alt="Setting"/>
</div>

侧边栏选中SSH Key选项,

<div align=center>
<img src="http://a3.qpic.cn/psb?/V14Ifnin2f6pWC/OwCc0h8Gzg4cchE4fmmBVlJGy4yQd0WbOEcTjWmbnOQ!/b/dA0BAAAAAAAA&bo=XAhGAgAAAAADADU!&rf=viewer_4" width="500" height="150" alt="SSH-KEY"/>
</div>

点击图中右侧"new ssh key" ，新建一个ssh key, 输入"Title"和公钥的内容即可。
	
4.测试

万事俱备，只欠东风，现在我们就将对之前的努力进行测试，如果出现下图，那么代表你已经成功了，在此恭喜

<div align=center>
<img src="http://a2.qpic.cn/psb?/V14Ifnin2f6pWC/LyOcAJGcyKOE2Y4bz0K5v.MC.9CWbhROlhpDawkrnZo!/b/dOUAAAAAAAAA&bo=mgXGAAAAAAADAHw!&rf=viewer_4" width="500" height="80" alt="Testing"/>
</div>

当然，如果出现错误，也不要慌张，可以仔细找出错误的原因，具体错误请参考官网！

<测试官网：<https://help.github.com/articles/testing-your-ssh-connection/>

####GitHub中Git的使用
本小结主要讲Git在GitHub上的使用！

##GitHub WiKi
大家都知道维基百科(WiKipedia)，WiKi我认为也就是相当于自己的维基百科，可以存储自己学到的知识，以供后来者分享！所以自己就先讲一下GitHub上的Wiki，毫无疑问，又将是从安装部署开始：
###GitHub WiKi的安装与部署
首先需要讲一下gollum，这是一个WiKi系统(*暂时我是这样理解的！*)，但是这个WiKi系统最与众不同的则是，它同时支持Git(*分布式版本控制系统*)和markdown(*文本标记语言,不要想的太高端啊！*)。

安装gollum：

< 安装教程：<http://coderlt.coding.me/2016/05/01/build-github-wiki/>

安装完gollum之后，下来我们就要将GitHub中的WiKi Clone到本地。在执行操作时，首先需要明确一下，GitHub中repo的一般地址形式：git@github.com:[user_name]/[repo_name]，例如本人的GitHub其中一个仓库的地址即为git@github.com:belivem/belivem.github.com.git。而WiKi的地址一般形式为git@github.com:belivem/belivem.github.com.wiki.git具体操作步骤如下：

1. 在GitHub上新建一个仓库，并开通WiKi
2. 

    
