Assume the environment is Clemson Palmetto Cluser
## request node on Palmetto
```
qsub -I -l select=1:ncpus=10:ngpus=2:gpu_model=v100:mem=100gb,walltime=72:00:00
```
## setup node
```
module add cuda-toolkit/9.0.176
module add cuDNN/10.0v7.4.2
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

## install bazel 
follow the instruction at https://qiita.com/madaikiteruyo/items/4232f2b94d3ddaeb6fed