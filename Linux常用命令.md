Linux常用命令

1. pwd   查看当前路径

2. cd  路径：转到目标路径

3. cd ..    返回上一级目录

4. cd ~    返回当前用户的根目录

5. cd /    返回系统根目录

6. ls    展示当前目录的可视文件

7. ll    展示当前目录下文件的基本信息，包括权限、属主、创建时间线和文件名

8. ls -a    展示当前目录下的所有文件，含隐藏文件

9. mkdir  file：创建文件夹

10. rmdir  file：删除文件夹

11. touch  file：创建空文件

12. rm -f  file：删除文件

13. rm -rf   fold：删除文件夹

14. tar -cvf  file.tar  file.txt :打包文件（夹）

15. tar -zcvf  file.tar.gz  file.txt：打包后压缩gzip文件

16. tar -xvf  file.tar :解包值当前目录             tar -xvf file.tar  -C  demo：解包值demo文件夹

17. tar -zxvf  file.tar.gzip file.txt :解包解压缩

18. mv file file2：剪切重命名

19. cp  file ../demo：复制file到上层的demo文件夹

20. cat file：查看文件内容从第一行开始

21. tac   file：从最会一行开始查看文件内容

22. more  分页查看

23. less      按页或按窗口打印文件内容，在查看包含大量文本数据的大文件时是非常有用和高效的；按q退出

    more与less区别：

    more只能往前看，不能回看；less可以j,k键上下翻看

    less不必读整个文件，加载速度更快；

    less退出后不会留下刚显示的内容，more会

24. nl  file：显示的时候输出行号，相当于cat -n file

25. head  file：默认查看前十行         head -n 20 file ：查看前20行       

26. tail  file：默认查看后20行

    tail  -f  file：监控查看文件，当file持续输出的时候查看后续文件，Ctrl+C退出

    head  -n 20  file | tail  -10 ：查看11~20行

27. |：管道符，在前面命令的基础上执行下一个命令

28. vi file：编辑

    进入编辑：i

    编辑完成：按ESC，然后：wq保存退出；：w保存；：q退出，：q!强制退出

29. echo    “hello world” > file：覆盖写入内容到file       echo “hello world” 》file：追加写入内容到file

30. find    .  -name  "*.java":查找当前目录扩展名为Java的文件

    find区分大小写，把-name改成-iname即可；“"可以用\替代：\.java

31. grep   ：查找匹配条件的行；find是查找匹配条件的文件

    cat file | grep 5 查找文件中包含“5”的行

32. --help：查找命令的用法   grep --help

33. chmod 777 file：任何用户都有读写执行的权限（r:4,w:2,x:1）

34. -rwx rwx r--：文件类型（- or d）+属主读写执行+属组读写执行+其他用户读写执行

35. chear：清屏

36. ifconfig：显示网络设备信息

37. ping

38. netstat -anp：查看端口使用情况        netstat  -anp  |  grep 80：查看80端口使用情况

39. ps -ef：查看所有进程        ps  -ef | grep  java ：查看Java进程

40. kill  -9  java_port：杀掉java_port进程

41. df -h：查看磁盘信息

42. sed：批量替换     sed 's/test/trial/g' data4.txt  替换data4.txt中的test为trial

43. top  按照CPU占用情况，显示进程