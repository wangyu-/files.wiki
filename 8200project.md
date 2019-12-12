#### 申请机器
```qsub -I -l select=1:ncpus=40:ngpus=2:gpu_model=v100:mem=100gb,walltime=72:00:00```   #申请2个GPU，免得有人在同一机器上跑，性能测试不准 

#### 做第一个实验 (在metaflow自己的inference engine上运行网络)

```module add cuda-toolkit/9.0.176```

```module add cuDNN/9.0v7```   (`cuDNN/7.0v4.0`和`cuDNN/8.0v5.1`不能编译) (`cuDNN/8.0v7`貌似也可以，没试过tensorflow，其它可以跑)

进入`jiazhihao-metaflow_sysml19-d1ddcc5/code`目录，运行`make gpu`

回到`jiazhihao-metaflow_sysml19-d1ddcc5/`目录，运行:

```./mf --dnn squeezenet```

#### 做第三个实验 (导出网络，在tensorflow和tensorflow XLA上运行)

在第一个实验基础上：
```module load anaconda3/5.0.1```

```conda create -n tf_env pip python=3.6```

```source activate tf_env```

```pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.5.0-cp36-cp36m-linux_x86_64.whl```  (把1.5.0换成1.12.0可以安装，但是最后运行的时候有问题)

在`jiazhihao-metaflow_sysml19-d1ddcc5/`目录，运行:
```./mf --dnn squeezenet --export opt_sq```   #导出优化的网络

```./mf --dnn squeezenet --export noopt_sq --noopt```   #导出未优化的网络

进入`jiazhihao-metaflow_sysml19-d1ddcc5/tensorflow_py`，编辑tf_executor.py，把所有出现的xrange改成range。

运行：
```
python tf_executor.py --graph_file ../opt_sq
python tf_executor.py --graph_file ../noopt_sq
```

运行:
```
python tf_executor.py --graph_file ../opt_sq --xla
python tf_executor.py --graph_file ../noopt_sq --xla
```

#### note
第二个实验因为palmetto上没有tensorRT,做不了

squeezenet参数可以换成 inception, resnet50, or rnntc

palmetto上的V100机器有2个GPU,可以在做实验前先运行“export CUDA_VISIBLE_DEVICES=0”，这样可以强制CUDA只使用一个GPU，跟作者环境比较像。

#### note2
cuDNN/9.0v7貌似有bug

cuDNN换成
`module add cuDNN/10.0v7.4.2`

tensorflow换成
```pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/linux/gpu/tensorflow_gpu-1.12.0-cp36-cp36m-linux_x86_64.whl```
