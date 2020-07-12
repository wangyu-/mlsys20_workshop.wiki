Assume the environment is Clemson Palmetto Cluser
## request node on Palmetto
```
qsub -I -l select=1:ncpus=10:ngpus=2:gpu_model=v100:mem=100gb,walltime=72:00:00
```
## setup node
```
module add cuda-toolkit/9.0.176
module add cuDNN/10.0v7.4.2
module add gcc/6.3.0
module load anaconda3/5.0.1
export CUDA_VISIBLE_DEVICES=0
```
## create and activate conda envionment
```
conda create -n test_env pip python=3.6
```

```
source activate test_env
```
(all insructions below are inside test_env environment of conda)

## download and unzip source of tensorflow v1.12.0
```
wget https://github.com/tensorflow/tensorflow/archive/v1.12.0.tar.gz
tar -zxvf v1.12.0.tar.gz
```

## clone "export" branch of this repo
```
git clone https://github.com/wangyu-/mlsys20_workshop
cd mlsys20_workshop
git checkout export
```

## patch the tensflow source by using the file in this repo
```
cp mlsys20_workshop/tf_patch/executor.cc tensorflow-1.12.0/tensorflow/core/common_runtime/executor.cc
cp mlsys20_workshop/tf_patch/cuda_dnn.cc tensorflow-1.12.0/tensorflow/stream_executor/cuda/cuda_dnn.cc
cp mlsys20_workshop/tf_patch/stream.cc tensorflow-1.12.0/tensorflow/stream_executor/stream.cc
```

## install bazel for build tensorflow
follow the instructions at https://qiita.com/madaikiteruyo/items/4232f2b94d3ddaeb6fed

## build and install the patched tensorflow
follow the insturctions at https://qiita.com/madaikiteruyo/items/90030c6cc42512452388

when install numpy:

use `pip install numpy==1.18.0` instead  of `pip install numpy`

while running ./configure:

answer `y` for `Do you wish to build TensorFlow with CUDA support? [y/N]`

answer `/software/cuda-toolkit/9.0.176` for `Please specify the location where CUDA 9.0 toolkit is installed. Refer to README.md for more details. [Default is /usr/local/cuda]:`

answer `1.3` for `Please specify the NCCL version you want to use. If NCCL 2.2 is not installed, then you can use version 1.3 that can be fetched automatically but it may have worse performance with multiple GPUs. [Default is 2.2]:`

for others, just use the default value

## build and export graph of original metaflow

before build, it's suggested to change `REPEAT_TIMES` in ops.h from `8` to `500`, and `num_runs` in `ops_cudnn.cu` from `10` to `100`

