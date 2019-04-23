# 分布式与云计算实验报告

# 一、实验环境调研

## hadoop版本调研

#### hadoop 0.x-1.x版
比较老的版本，实现的功能基本上是仿照google的GFS+Mapreduce论文
#### hadoop 2.x版

主要改进如下：

HDFS增加standy namenode,解决namenode单点故障问题。

HDFS增加federation功能，解决namenode水平扩展问题。

计算部分增加Yarn计算框架，原来的mapreduce作为yarn下的一个模型。Yarn还支持其他计算模型，比如spark也可以运行在yarn框架下。

#### hadoop 3.x版本

主要改进如下：

HDFS支持reed solomon编码，可以用更少的空间实现同样的可靠性(跟普通的replica方式相比)。

HDFS支持多个standy namenode, 进一步改善namenode单点故障问题。

mapreduce本地性改进，性能提高30%。

#### 版本选择

0.x-1.x版本年代太久远，故不选择。 hadoop 3.x跟2.x版相比，改进并没有1.x到2.x那么大；另外考虑到3.0版是2017年发布的，网上资料比较少，所以最终选择了2.x系列里的最新版本hadoop 2.9.2。

## 其他实验环境的调研和选择

考虑到商业公司里的hadoop集群大多运行在linux上，所以实验的操作系统选择为Linux。 发行版为比较注重稳定性的Red Hat Enterprise Linux，版本号为RHEL7。

因为自己只有一台电脑，所以选择把集群运行在5台虚拟机上，虚拟机软件为比较稳定且自己比较熟悉的Vmware，版本号为VMware Pro 15.0.2。

# 二、环境搭建流程及问题

## 实验环境

宿主机：Thinkpad x220，cpu为i5 2540m，内存16gb，win10操作系统。

VMware版本：VMware Pro 15.0.2

虚拟机操作系统: Red Hat Enterprise Linux 7

## 配置虚拟机

#### 创建新虚拟机

给虚拟机分配2G内存30g硬盘。(考虑到master机器要同时承担master和slave的任务，所以给master机器多分配了一些内存，master内存为2.5g)

网卡选用NAT方式。因为桥接方式获取的IP地址会随着上层路由器的变化而变化，所以不采用桥接方式。

网卡配置如图：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture3.PNG)

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture2.PNG)

给虚拟机安装RHEL7操作系统，默认用户为wangyu

把上述虚拟机clone 4次，一共五个:分别为master、slave1、slave2、slave3、slave4，最终效果如图：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture8.PNG)

## IP、hosts、hostname相关设置

#### IP设置

经过实际测试，VMware自动分配IP方式有时IP会变，造成IP不固定，给实验添加麻烦。 所以选用手动给虚拟机设置IP的方式,如图：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture4.PNG)

(这个在RHEL7的图形界面里就可以设置，不需要像网上说的一样在命令行改配置)

(这一步，和后面绝大多数步骤，需要在每台机器上都执行，后面不再说明)

#### 修改/etc/hosts

用vim打开`/etc/hosts`，把下述内容加到文件末尾
```
192.168.22.128	master
192.168.22.130	slave1
192.168.22.129	slave2
192.168.22.131	slave3
192.168.22.132	slave4
```
(改系统文件需root权限，需要用root账户或用su命令，下同，后面不再反复说明)

#### 修改hostname
以master为例，用如下命令修改hostname:
```
hostname master
```

上述修改立即生效，但是重启后会失效。为了让hostname的修改在重启后继续有效，还需要如下命令：

```
echo master > /etc/hostname
```

## java相关

因为rhel7自带了openjdk-1.8.0.191.b12，满足hadoop 2.9.2的运行要求，所以无需再另行安装java。

另外，网上常见的添加JAVA_HOME、JRE_HOME、CLASSPATH、PATH环境变量的步骤经测试也不是必需的，只要在hadoop-env.sh（后面会提到）中设置好java的路径就可以了。 

## ssh信任关系

首先用ssh-keygen生成ssh证书，执行如下命令，一直按回车就可以：
```
ssh-keygen -t rsa
```

下一步通常的方式是，手动拷贝`~/.ssh/id_rsa.pub`的内容添加到另一台机器的`~/.ssh/authorized_keys`里。

不过实际上只要不是特别旧的发行版都自带了ssh-copy-id这个命令，可以更方便得添加信任关系，免去大量手动重复操作。要使master机器可以无密码访问slave1，只需要在master机器上执行：

```
ssh-copy-id wangyu@slave1
```
(按提示，输入一次密码，信任关系就添加好了)

## 防火墙

用如下命令关闭防火墙：

```
systemctl disable firewalld
```

## 一些验证

验证master是否能ping通每个slave机器。

验证master是否可以无密码登陆每个slave机器。

如果没问题再进行下一步。

## 安装配置hadoop(所有机器)

本小节大部分步骤只需要在master上操作，操作好后用rsync命令把hadoop的整个目录同步到各个slave机器上即可。

#### 准备目录

创建/home/wangyu/hadoop目录:
```
mkdir -p /home/wangyu/hadoop
```
创建tmp和hdfs目录：
```
mkdir -p /home/wangyu/hadoop/tmp
mkdir -p /home/wangyu/hadoop/hdfs
```

#### 下载安装hadoop

进入/home/wangyu/hadoop目录，执行：

```
cd /home/wangyu/hadoop
wget https://archive.apache.org/dist/hadoop/core/hadoop-2.9.2/hadoop-2.9.2.tar.gz
```

解压：
```
tar -zxvf hadoop-2.9.2.tar.gz
```
#### 编辑hadoop-env.sh
用vim打开/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop/hadoop-env.sh文件，找到export JAVA_HOME一行，把它指向自己的java安装目录：
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64/
```

#### 新建slaves文件
在/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop目录下新建slaves文件，内容如下：
```
master
slave1
slave2
slave3
slave4
```

#### 修改core-site.xml
向/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop/core-site.xml中加入：
```
<configuration>
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://master:9000</value>
	</property>
	<property>
		<name>hadoop.tmp.dir</name>
		<value>file:/usr/local/hadoop/tmp</value>
		<description>Abase for other temporary directories.</description>
	</property>
</configuration>
```

#### 修改hdfs-site.xml
向/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop/hdfs-site.xml中加入：
```
<configuration>
	<property>
		<name>dfs.namenode.secondary.http-address</name>
		<value>master:50090</value>
	</property>
	<property>
		<name>dfs.replication</name>
		<value>3</value>
	</property>
	<property>
		<name>dfs.namenode.name.dir</name>
		<value>file:/usr/local/hadoop/hdfs/name</value>
	</property>
	<property>
		<name>dfs.datanode.data.dir</name>
		<value>file:/usr/local/hadoop/hdfs/data</value>
	</property>
</configuration>
```

#### 修改mapred-site.xml
向/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop/mapred-site.xml中加入：
```
<configuration>
	<property>
		<name>mapreduce.framework.name</name>
		<value>yarn</value>
	</property>
	<property>
		<name>mapreduce.jobhistory.address</name>
		<value>master:10020</value>
	</property>
	<property>
		<name>mapreduce.jobhistory.webapp.address</name>
		<value>master:19888</value>
	</property>
</configuration>
```

#### 修改yarn-site.xml
向/home/wangyu/hadoop/hadoop-2.9.2/etc/hadoop/yarn-site.xml中加入：
```
<configuration>
	<property>
		<name>yarn.resourcemanager.hostname</name>
		<value>master</value>
	</property>
	<property>
		<name>yarn.nodemanager.aux-services</name>
		<value>mapreduce_shuffle</value>
	</property>
</configuration>
```

#### 同步配置好的hadoop目录到各个slave

以同步到slave1为例，在master机器上执行：
```
rsync -avz /home/wangyu/hadoop wangyu@slave1:~
```

rsync的好处是可以断点续传和压缩，一般比较新的linux发行版默认自带，如果没有rsync用scp拷贝也可以。

## hadoop配置 

(这部分只需要在master机器上做)

#### 添加环境变量

为了方便，可以把hadoop/bin目录添加到环境变量，运行如下命令即可：

```
export PATH=$PATH:/home/wangyu/hadoop/hadoop-2.9.2/bin
```

如果需要每次开机自动添加此环境变量，可以把上述命令追加到~/.bashrc后面

#### 执行namenode格式化
```
hadoop namenode -format
```

#### 启动hadoop
进入/home/wangyu/hadoop/hadoop-2.9.2/sbin目录，执行：
```
sh start-all.sh
```
输出如下：
```
[wangyu@master sbin]$ sh start-all.sh 
This script is Deprecated. Instead use start-dfs.sh and start-yarn.sh
Starting namenodes on [master]
master: starting namenode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-namenode-master.out
master: starting datanode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-datanode-master.out
slave3: starting datanode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-datanode-slave3.out
slave4: starting datanode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-datanode-slave4.out
slave1: starting datanode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-datanode-slave1.out
slave2: starting datanode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-datanode-slave2.out
Starting secondary namenodes [master]
master: starting secondarynamenode, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/hadoop-wangyu-secondarynamenode-master.out
starting yarn daemons
starting resourcemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-resourcemanager-master.out
slave3: starting nodemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-nodemanager-slave3.out
master: starting nodemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-nodemanager-master.out
slave2: starting nodemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-nodemanager-slave2.out
slave1: starting nodemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-nodemanager-slave1.out
slave4: starting nodemanager, logging to /home/wangyu/hadoop/hadoop-2.9.2/logs/yarn-wangyu-nodemanager-slave4.out
```
(忽略第一行的Deprecated,虽然提示Deprecated，实际上没问题)

#### 验证
##### 在master上查看java进程
```
[wangyu@master sbin]$ jps
22034 NameNode
22707 NodeManager
22582 ResourceManager
22152 DataNode
22332 SecondaryNameNode
23071 Jps
```
##### 在各个slave上查看java进程
```
[wangyu@slave1 ~]$ jps
11062 Jps
10633 DataNode
10795 NodeManager
```

##### 查看hdfs的监控页面

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture5.PNG)

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture6.PNG)

##### 查看yarn的监控页面

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture7.PNG)

##### 验证hdfs功能是否正常

方法就是用`hadoop fs -put`命令向hdfs上传几个文件，然后执行`hadoop fs -lsr /`验证。 因为后面的词频统计实验会提到这些命令，这里就不累述了。

# 三、map reduce原理
## MapReduce简介
MapReduce是一种并行可扩展计算模型，并且有较好的容错性，主要解决海量离线数据的批处理。实现下面目标
* 易于编程
* 良好的扩展性
* 高容错性
## MapReduce中的各种角色和作用
MapReduce由JobTracker和TaskTracker组成。JobTracker负责资源管理和作业控制，TaskTracker负责任务的运行。
（这里描述的是经典的MapReduce模型，后面会谈引入YARN后的变化）
## MapReduce程序执行流程
程序执行流程图如下：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/mapreduce/1.jpg)

1. 开发人员编写好MapReduce program，将程序打包运行。
2. JobClient向JobTracker申请可用Job，JobTracker返回JobClient一个可用Job ID。
3. JobClient得到Job ID后，将运行Job所需要的资源拷贝到共享文件系统HDFS中。
4. 资源准备完备后，JobClient向JobTracker提交Job。
5. JobTracker收到提交的Job后，初始化Job。
6. 初始化完成后，JobTracker从HDFS中获取输入splits(作业可以该启动多少Mapper任务)。
7. 与此同时，TaskTracker不断地向JobTracker汇报心跳信息，并且返回要执行的任务。
8. TaskTracker得到JobTracker分配(尽量满足数据本地化)的任务后，向HDFS获取Job资源(若数据是本地的，不需拷贝数据)。
9. 获取资源后，TaskTracker会开启JVM子进程运行任务。

## MapReduce工作原理

工作原理图如下：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/mapreduce/2.jpg)
#### map task
程序会根据InputFormat将输入文件分割成splits，每个split会作为一个map task的输入，每个map task会有一个内存缓冲区，
输入数据经过map阶段处理后的中间结果会写入内存缓冲区，并且决定数据写入到哪个partitioner，当写入的数据到达内存缓冲
区的的阀值(默认是0.8)，会启动一个线程将内存中的数据溢写入磁盘，同时不影响map中间结果继续写入缓冲区。在溢写过程中，
MapReduce框架会对key进行排序，如果中间结果比较大，会形成多个溢写文件，最后的缓冲区数据也会全部溢写入磁盘形成一个溢写
文件(最少有一个溢写文件)，如果是多个溢写文件，则最后合并所有的溢写文件为一个文件。

#### reduce task
当所有的map task完成后，每个map task会形成一个最终文件，并且该文件按区划分。reduce任务启动之前，一个map task完成后，
就会启动线程来拉取map结果数据到相应的reduce task，不断地合并数据，为reduce的数据输入做准备，当所有的map tesk完成后，
数据也拉取合并完毕后，reduce task 启动，最终将输出输出结果存入HDFS上。

## MapReduce中Shuffle过程

Shuffle的过程：描述数据从map task输出到reduce task输入的这段过程。
我们对Shuffle过程的期望是：
* 完整地从map task端拉取数据到reduce task端 
* 跨界点拉取数据时，尽量减少对带宽的不必要消耗
* 减小磁盘IO对task执行的影响
 
先看map端：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/mapreduce/3.jpg)

split被送入map task后，程序库决定数据结果数据属于哪个partitioner，写入到内存缓冲区，到达阀值，开启溢写过程，进行key排序，
如果有combiner步骤，则会对相同的key做归并处理，最终多个溢写文件合并为一个文件。
 
再看reduce端：

![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/mapreduce/4.jpg)

多个map task形成的最终文件的对应partitioner会被对应的reduce task拉取至内存缓冲区，对可能形成多个溢写文件合并，最终
作为resuce task的数据输入 。

## MapReduce编程主要组件
InputFormat类：分割成多个splits和每行怎么解析。  

Mapper类：对输入的每对<key,value>生成中间结果。

Combiner类：在map端，对相同的key进行合并。

Partitioner类：在shuffle过程中，将按照key值将中间结果分为R份，每一份都由一个reduce去完成。

Reducer类：对所有的map中间结果，进行合并。

OutputFormat类：负责输出结果格式。

## 引入YARN后的变化，YARN解决的问题

MapReduce由以下缺点：
* JobTracker挂掉，整个作业挂掉，存在单点故障
* JobTracker既负责资源管理又负责作业控制，当作业增多时，JobTracker内存是扩展的瓶颈
* map task全部完成后才能执行reduce task，造成资源空闲浪费

YARN设计考虑以上缺点，对MapReduce重新设计：
* 将JobTracker职责分离，ResouceManager全局资源管理，ApplicationMaster管理作业的调度
* 对ResouceManager做了HA设计
* 设计了更细粒度的抽象资源容器Container

# 四、单词统计实验及关键代码分析

## 实验过程和结果

说明：这里使用的方法是直接调用hadoop提供的底层接口，绕过了eclipse安装和插件配置的步骤，简化了《实验指导》上的操作。

### 增加环境变量 

在任意一个目录，把下面文件存为`env.sh`
```
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.191.b12-1.el7_6.x86_64/   #指向你的jdk/jre目录，修改成跟hadoop_env.sh中的一样的就可以了。
export HADOOP_HOME=/home/wangyu/hadoop/hadoop-2.9.2/    #指向你的hadoop所在的目录。
export PATH=${JAVA_HOME}/bin:${HADOOP_HOME}/bin:${PATH}
export HADOOP_CLASSPATH=${JAVA_HOME}/lib/tools.jar
```
运行`. env.sh`。这样当前shell就添加了这些环境变量了，但是每新开的shell，还是需要运行`. env.sh`才会有这些环境变量。 （也可以把上述内容加到`.bashrc`里，避免每次添加）

###  编译和打包wordcount程序
#### 1. 准备源码
在任意一个目录，把下面文件保存成`WordCount.java`
```
import java.io.IOException;
import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {

  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(Object key, Text value, Context context
                    ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        context.write(word, one);
      }
    }
  }

  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                       ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      context.write(key, result);
    }
  }

  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    Job job = Job.getInstance(conf, "word count");
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```
#### 2.编译
在同一目录运行:
```
hadoop com.sun.tools.javac.Main WordCount.java
```

成功后，目录下会多出`WordCount.class` `WordCount$IntSumReducer.class` `WordCount$TokenizerMapper.class`三个文件。
#### 3.打包
在同一目录运行:
```
jar cf wc.jar WordCount*.class
```
成功后产生`wc.jar`。
### 准备数据
#### 1.在宿主机上准备一些英文的文本文件，保存到data目录
![](https://raw.githubusercontent.com/wangyu-/files/master/images/ds_lab/Capture.PNG)

图里面是3本英文小说。实际上只要自己随便找一些有一定数据量的英文文本就好，命名也不需要按照图里命名成`1.txt` `2.txt` `3.txt`，只要放到data文件夹下就可以了，因为后面的mapreduce输入是以整个目录为单位的。
#### 2.把data目录传到虚拟机
方法不限。比如 直接拖拽/挂载共享目录/scp/`ctrl-c ctrl-v`/拷到U盘再把U盘给虚拟机，只要虚拟机支持都可以的。
#### 3.把data目录传到hadoop集群
在虚拟机内，data所在的目录，执行：
```
hadoop fs -mkdir /input/  #在hdfs上建立一个/input目录
hadoop fs -put ./data /input/ #把data目录上传到hdfs的/input目录
```
成功后运行`hadoop fs -lsr /input/`会看到如下输出：
```
[wangyu@master ~]$ hadoop fs -lsr /input/
lsr: DEPRECATED: Please use 'ls -R' instead.
drwxr-xr-x   - wangyu supergroup          0 2019-03-31 01:50 /input/data
-rw-r--r--   2 wangyu supergroup     576447 2019-03-31 01:50 /input/data/1.txt
-rw-r--r--   2 wangyu supergroup     832870 2019-03-31 01:50 /input/data/2.txt
-rw-r--r--   2 wangyu supergroup     576447 2019-03-31 01:50 /input/data/3.txt
```

### 提交mapreduce任务，统计词频
#### 1. 提交任务
在`wc.jar`所在的目录，运行：
```
hadoop jar wc.jar WordCount /input/data/ /output/wordcount1/
```
(部分)输出如下：
```
[wangyu@master ~]$ hadoop jar wc.jar WordCount /input/data/ /output/wordcount1/
19/03/31 01:56:34 INFO client.RMProxy: Connecting to ResourceManager at master/192.168.22.128:8032
19/03/31 01:56:34 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
19/03/31 01:56:35 INFO input.FileInputFormat: Total input files to process : 3
19/03/31 01:56:35 INFO mapreduce.JobSubmitter: number of splits:3
19/03/31 01:56:35 INFO Configuration.deprecation: yarn.resourcemanager.system-metrics-publisher.enabled is deprecated. Instead, use yarn.system-metrics-publisher.enabled
19/03/31 01:56:36 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1554007436914_0004
19/03/31 01:56:36 INFO impl.YarnClientImpl: Submitted application application_1554007436914_0004
19/03/31 01:56:36 INFO mapreduce.Job: The url to track the job: http://master:8088/proxy/application_1554007436914_0004/
19/03/31 01:56:36 INFO mapreduce.Job: Running job: job_1554007436914_0004
19/03/31 01:56:49 INFO mapreduce.Job: Job job_1554007436914_0004 running in uber mode : false
19/03/31 01:56:49 INFO mapreduce.Job:  map 0% reduce 0%
19/03/31 01:57:08 INFO mapreduce.Job:  map 33% reduce 0%
19/03/31 01:57:13 INFO mapreduce.Job:  map 67% reduce 0%
19/03/31 01:57:18 INFO mapreduce.Job:  map 100% reduce 0%
19/03/31 01:57:22 INFO mapreduce.Job:  map 100% reduce 100%
19/03/31 01:57:24 INFO mapreduce.Job: Job job_1554007436914_0004 completed successfully
```
看到successfully就可以进行下一步了。

#### 2. 查看生成了哪些文件
运行:
```
hadoop fs -lsr /output/wordcount1
```
输出：
```
[wangyu@master ~]$ hadoop fs -lsr /output/wordcount1
lsr: DEPRECATED: Please use 'ls -R' instead.
-rw-r--r--   2 wangyu supergroup          0 2019-03-31 01:57 /output/wordcount1/_SUCCESS
-rw-r--r--   2 wangyu supergroup     289349 2019-03-31 01:57 /output/wordcount1/part-r-00000
```
#### 3. 查看wordcount输出的内容
运行命令：
```
hadoop fs -cat /output/wordcount1/part-r-00000
```
输出：
```
[wangyu@master ~]$ hadoop fs -cat /output/wordcount1/part-r-00000
(1986_C1999),   1
(8      2
(Australia)     1
(New    1
(PO     1
(Though 2
(a      2
(also   2
(and    2
(as     2
...
```
(输出不是按词频的高低排序的，很乱)

运行下面的命令，排序一下再输出，前30高频词就统计出来了：
```
hadoop fs -cat /output/wordcount1/part-r-00000|sort -n -k2 -r|head -n 30
```
输出：
```
[wangyu@master ~]$ hadoop fs -cat /output/wordcount1/part-r-00000|sort -n -k2 -r|head -n 30
the     20626
and     8595
of      7730
to      7560
a       6601
was     4329
her     4168
in      3831
that    2913
she     2731
.       2598
it      2563
as      2317
his     2227
had     2216
with    2000
he      1957
at      1809
on      1793
Sabriel 1776
for     1747
The     1703
but     1596
from    1574
I       1566
be      1528
were    1316
She     1131
into    1129
would   1114
```

### 额外内容：自行设置reduce个数

在上面的WordCount.java中增加下面一行：
```
job.setNumReduceTasks(2);
```
重新编译jar和提交任务。

查看任务输出：
```
[wangyu@master wordcount2]$ hadoop fs -ls /output/wordcount12
Found 3 items
-rw-r--r--   2 wangyu supergroup          0 2019-04-12 23:55 /output/wordcount12/_SUCCESS
-rw-r--r--   2 wangyu supergroup     146009 2019-04-12 23:55 /output/wordcount12/part-r-00000
-rw-r--r--   2 wangyu supergroup     143340 2019-04-12 23:55 /output/wordcount12/part-r-00001
```
(可以看到生成了2个输出文件，每个文件对应一个reduce)

用修改后的命令统计top30词频：
```
hadoop fs -cat /output/wordcount12/part-r-00000 /output/wordcount12/part-r-00001|sort -n -k2 -r|head -n 30
```
（因为现在有2个输出文件，所以在执行hadoop fs -cat时后面要加2个参数）
命令输出：

```
[wangyu@master ~]$ hadoop fs -cat /output/wordcount12/part-r-00000 /output/wordcount12/part-r-00001|sort -n -k2 -r|head -n 30
the     20626
and     8595
of      7730
to      7560
a       6601
was     4329
her     4168
in      3831
that    2913
she     2731
.       2598
it      2563
as      2317
his     2227
had     2216
with    2000
he      1957
at      1809
on      1793
Sabriel 1776
for     1747
The     1703
but     1596
from    1574
I       1566
be      1528
were    1316
She     1131
into    1129
would   1114
```

## 关键代码分析

#### Mapper部分
```
  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{ 

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(Object key, Text value, Context context
                    ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        context.write(word, one);
      }
    }
  }
```
这个类为wordcount任务中mapper的实现。
```
 public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{ 
```
创建一个名为TokenizerMapper的类，继承自Mapper类。Object, Text, Text, IntWritable为4个泛型参数，分别为：输入的key类型，输入的value类型，输出的key类型,输出的value类型。

在wordcount例子中，map的输入为文本的一行相对于文件的便宜，value类型为一行文本的具体值。输出的key为一个单词，value为单词的出现次数，这个例子中,mapper输出的value始终唯一，等待后面的combiner和reduce合并。

```
private final static IntWritable one = new IntWritable(1);
```
定义一个值为1的IntWritable类。

```
private Text word = new Text();
```
一个text类型的临时缓冲变量。
```
StringTokenizer itr = new StringTokenizer(value.toString());
```
创建一个StringTokenizer itr,用来分割文本。

```
    while (itr.hasMoreTokens()) {
      word.set(itr.nextToken());
      context.write(word, one);
    }
```
用itr获得每个单词，把每个单词写到context中，也就是写到mapper的输出中。单词的数量为1，以便后面做合并。

#### Reducer部分
```
  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                       ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      context.write(key, result);
    }
  }
```
这个类为wordcount任务中combiner和reducer的实现。
```
  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
```
创建一个名为IntSumReducer的类，继承自Reducer类。Text,IntWritable,Text,IntWritable为4个泛型参数，分别为：输入的key类型，输入的value类型，输出的key类型,输出的value类型。
```
private IntWritable result = new IntWritable();
```
创建一个类型为IntWritable的变量result，用来存输出的value。

```
		int sum = 0;
		for (IntWritable val : values) {
			sum += val.get();
		}
```
values是value的数组，每个value中存的是单词个数，这段代码的作用是统计单词总数。因为在reduce端，相同的key的value被合并在一起送给reducer,所以这个操作是有效的。

```
		result.set(sum);
		context.write(key, result);
```
把一个单词的统计结果写到result中，再把key和result输出到context。

#### main函数部分
```
  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();      //创建一个配置
    Job job = Job.getInstance(conf, "word count"); //用刚才的配置创建一个新的任务，任务名为"word count"
    job.setNumReduceTasks(2);                      //设置reduce任务的个数
    job.setJarByClass(WordCount.class);        //告诉hadoop把哪个class所在的jar文件传到远端做mapreduce任务。
    job.setMapperClass(TokenizerMapper.class); //设置mapper
    job.setCombinerClass(IntSumReducer.class); //设置combiner，combiner可以在mapper端提前对输出做合并，减少网络传输。
                                               //在这个wordcount例子中，combiner直接设成跟reducer一样即可完成此操作
    job.setReducerClass(IntSumReducer.class);  //设置reducer
    job.setOutputKeyClass(Text.class);         //设置map和reduce的key的类型
    job.setOutputValueClass(IntWritable.class);//设置map和reduce的value的类型
                                               //注意，这个例子中map和reduce的输出类型是相同的，所以可以这样设置。
                                               //如果map和reduce的输出类型不相同，还要调用job.setMapOuputKey()和job.setMapOutputValue()对map的输出类型做单独设置
    FileInputFormat.addInputPath(job, new Path(args[0]));    //把输入路径设置成args中的第1个参数
    FileOutputFormat.setOutputPath(job, new Path(args[1]));  //把输出路径设置成args中的第2个参数
    System.exit(job.waitForCompletion(true) ? 0 : 1);        //等待任务结束，成功返回0，失败返回1
  }
```
注：代码的逐行分析在注释中。