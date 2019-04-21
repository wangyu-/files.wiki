### 说明

本文的方法是《实验3》ppt的简化，不需要安装eclipse和插件，所有操作只需要敲命令就可以完成。

### 环境

本文假定hadoop环境已经搭好，hdfs和yarn服务已经启动并正常运行。如果还没搭好，请参考 [这里](http://keyanjie.net/2019/03/29/Hadoop-installed-in-Ubuntu1604/)

hadoop版本为2.9.2。 

jdk版本为java-1.8.0-openjdk。

hadoop集群由三台虚拟机组成，主机名：master、slave1、slave2。 master这台主机即做master节点又做slave节点。所以，一共1个master节点，3个slave节点。下面的操作如果没特殊说明，均在master主机上执行。

#### 检查hdfs是否正常工作
查看监控页面
```
http://master:50070
```
(上面用的是默认端口，如果你在hadoop配置文件里设置过端口，就用新的端口，下同)
#### 检查yarn是否正常工作

查看监控页面
```
http://master:8088
```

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

图里面是3本英文小说，因为版权问题就不传上来了。只要自己随便找一些有一定数据量的英文文本就好，命名也不需要按照图里命名成`1.txt` `2.txt` `3.txt`，只要放到data文件夹下就可以了，因为后面的mapreduce输入是以整个目录为单位的。
#### 2.把data目录传到虚拟机
方法不限。比如 直接拖拽/挂载共享目录/scp/`ctrl-c ctrl-v`/拷到U盘再把U盘给虚拟机，看你的虚拟机支持哪种方式了。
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

用修改后的命令统计top30词频：
```
hadoop fs -cat /output/wordcount12/part-r-00000 /output/wordcount12/part-r-00001|sort -n -k2 -r|head -n 30
```
（因为reduce数设置成了2，所以在执行hadoop fs -cat时后面要加2个文件）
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
