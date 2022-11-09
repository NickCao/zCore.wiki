* 11.6~11.9 编写报告ppt 以及写代码文档。
* 11.5 将非阻塞方式的接收消息接口调通，添加好了注释，框架自测等。框架测试完毕，提交代码。
* 11.4 将半成品python服务器完善，设计协议每次指定id以及长度进行信息传输，在zCore内部增加distributed模块，暴露接口。阻塞方式的接收消息的框架已经调通。
* 11.3 最后一周报告，决定先把之前的python服务器完成，搭建一个能用的拓扑，对内核暴露接口，使得fs的工作可以进行，zCore之间的通讯先暂停。
* 11.2 zCore pr答复表示正在重构代码，不接受pr。增加ip的配置选项后，zCore和zCore通讯的tcp报错Illegal依然存在，未定位到问题在哪儿。
* 11.1 发现之前提的mac的issue说让自己改，所以尝试在编译选项中增加"IP=0"配置，最终传入到driver初始化部分完成ip配置，默认ip=1的为master，ip>1为slave。改动过程中发现原编译选项格式出错，对zCore提交pull request。
* 10.31 查找tcp报错Illegal的bug在哪儿，对比网卡上的包发现没有不同，单独用python写好的服务器和客户端进行测试，发现全部正常。
* 10.30 检测VDE拓扑结构没问题，zCore已经在一个虚拟的Ethernet中可以正常按照ip的收发包，但是在zCore和zCore通讯时会有tcp报错Illegal。
* 10.28~ 观察网卡上dump的包，在代码中硬改mac和IP检验VDE拓扑结构。
* 10.27 课上报告后向zCore提issue，报告了网卡将mac和ip写死的问题。
* 10.26 写这个文档。
* 10.23~ 发现zCore的网卡驱动的pci.rs部分调用网卡e1000.rs部分把ip和mac写死了。更改pci.rs写死的index变量，重新编译不同版本的zCore，使得不同的zCore的ip和mac不同，测试成功通讯，但发现新网络环境中zCore中的服务器与客户端tcp通讯有bug导致zCore中报错，待测试解决。不过看上去网络拓扑已经通了。
* 10.22 阅读zCore代码驱动逻辑，查找网络包中出现的固定的mac地址代码。
* 10.21 无论如何修改以及查阅qemu文档配置网卡都不能修改mac地址以及ip地址，推测zCore代码有问题。
* 10.20 上课沟通报告了目前已经将qemu连到一个虚拟交换机中，但是却地址冲突的进度。被老师要求写文档。
* 10.19 重新编译qemu，打开--enable-vde开关以支持vde。遇到bug`C header 'libvdeplug.h not found'`，队友猜测Debian 把vde2和这个包拆开了，安装libvdeplug-dev包后成功解决问题，运行`qemu-system-riscv64 -netdev help`发现已经支持vde后端。通过dump包测试发现多个qemu机器mac以及ip地址冲突，仍然无法通讯，但是已经可以冲突，说明在一个局域网中。
* 具体方法为在ubuntu 20.04环境中运行`vde_switch -F -sock /tmp/myswitch`模拟交换机 ，qemu网络参数为`-netdev vde,id=net1,sock=/tmp/myswitch`连接交换机。
* 10.18 通过尝试以及阅读文档，猜测qemu 在默认版本中不支持vde，运行`qemu-system-riscv64 -netdev help`查看netdev支持的后端类型，发现确实是这样。
* 10.17 安装vde2包，阅读[vde文档](https://github.com/virtualsquare/vde-2)，在ubuntu 20.04 环境运行成功vde_switch模拟交换机，但无法与qemu通讯，dump网卡上的包之后猜测是qemu的问题。
* 10.16 在zCore中编写出一个简单版本的TCP服务器用于测试网络。尝试在zCore中查看info!，至今失败。。。
* 10.15 通过之前的外部接口（hostfwd），测试zCore里跑TCP服务器的可行性。
* 10.14 查询VDE文档，发现没啥文档讲述如何连接qemu。和队友讨论不同zCore如何做出服务器与客户端的差异，决定可以之后编译时传入参数。
* 10.13 中期报告，成功让三个zCore与WSL环境里的server.py TCP服务器通讯，但老师要求要把分布式master节点也放到zCore里跑，和同学研究，尝试通过VDE技术路线达成让qemu里面zCore相互通讯的网络环境。
* 10.12 成功连通zCore网络端口与WSL网络端口，使得server.py和zCore可以通讯，具体配置方式见https://www.qemu.org/docs/master/system/qemu-manpage.html中netdev的讲解。
* 简单而言可以通过qemu配置`-netdev user,id=net1,guestfwd=tcp:10.0.2.100:1234-tcp:127.0.0.1:1234`(注意不能有空格)能够使得zCore连接10.0.2.100:1234的包转发到WSL地址为127.0.0.1:1234的TCP服务器上，通过qemu配置`-netdev user,id=net1,hostfwd=tcp::1234-10.0.2.16:1234` 能够使得WSL的客户端连接zCore的ip地址为10.0.2.16的TCP服务器的1234端口。
* 10.11 发现修改的编译选项完全没运行，了解后得知使用cargo xtask运行的编译选项在`xtask/src/build.rs`里面，更改后成功调试。
* 10.10 网络通讯难以调试，查看[qemu Networking 文档](https://wiki.qemu.org/Documentation/Networking) 成功把网卡上的网络包dump到文件里，具体方式为在qemu编译时增加`-object filter-dump,id=f1,netdev=net1,file=dump.dat`
* 10.9 尝试探寻zCore网络与WSL网络端口通信方式，编写server.py作为master服务器，尝试与zCore内核通讯。
* 10.8 尝试在zCore启动时增加代码，更新Cargo.toml 增加smoltcp、executor依赖，成功在内核启动时调用异步网络请求代码。
* 10.5~ 看zCore文档以及代码，理解zCore网络部分的代码逻辑，观察tcp测例。
* 10.4 zCore启动成功，在检查时panic，定位在检查设备树代码，发现qemu版本问题，更新qemu版本为7.1.0后成功运行zCore环境。
* 10.3 在本机WSL中尝试运行zCore，编译器报错'Cannot allocate memory' 查找发现WSL分配内存不够，在配置文件`.wslconfig`更改为4G，更改后解决问题。
* 9.29 沟通任务分配，了解shadowfs对通信框架的需求，准备在zCore上进行开发分布式通讯框架。