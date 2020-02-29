### Pepare the Environment and Compile

1. use a linux machine with Nvidia GPU. Make sure you have `nvidia-smi` tool avaliable, we use it for measuring power.

2. install `cuda-toolkit/9.0.176` and `cuDNN/10.0v7.4.2` libraries

3. clone the repo, and cd into `code/` directory, run make

##### Note
If you are using Clemson Palmetto cluser, there is a `qsub.txt` to help you get the machine in step1, and a `module.txt` to help you install the libraries in step2.

### Usage
#### Before Usage

If you are not using V100 GPU, delete `db.txt` so that the program will do measurement fro scratch, since the existing data in `db.txt` was for V100. After doing this, the first run of the program for each DNN graph will cost 1~2 hours, in order to do some initial measurement.

Even though you are using V100, if you don't mind waiting,  it's still suggested to delete `db.txt` and generate it for yourself, since there is no guarentee your V100 is exactly same as mine.

#### General Usage

Fisrt, let's see an example:
```
./mf --dnn squeezenet --params "0.5,0,0.5|0.843,1,77.40|1.05,300|50|1"
```
Then, let's see the meaning of each parameters:
```
./mf --dnn <graph> --params "<w_t>,<w_p>,<w_e>|<n_t>,<n_p>,<n_e>|<alpha>,<max_step>|<log_period>|<d>"
```
`graph` specifies the DNN graph, values can be `squeezenet` `inception` `resnet50`.

`w_t` `w_p` `w_e`: we use a cost function of `Cost()=w_t*time+w_p*power+w_e*energy` by default. `w_t` `w_p` `w_e` are weights of time, power and energy in the cost function. If you are only interested in inference time, you can set `w_t` to 1, and `w_p` `w_e` to 0.  

`n_t` `n_p` `n_e`: they are normalizers of time, power and energy. Before we pass time,power and energy to the cost function they are divided by the normalizers first. With normalizers, the value of time,power and energy can be normalized to around 1, so that when you add them together with weights, the weights have more reasonable value. If you do not want to use normilizer, set them to 1.

`alpha` is the `alpha` parameter of outer search.

`max_step` is how many step we run outer search at max. This might be useful if you want to terminate before the outer search is done.

`log_period`: For example with 50, the program prints the search process for every 50 step.

`d`: The `d` parameter of inner search. Note that only `d=1` or `d=2` works in this code, because we only implemented them.  In addition, there is a also a `d=0` that works, it's only for experiment purpose, do not use.

there is also a `--po` parameter, example:
```
./mf --dnn squeezenet --params "0.5,0,0.5|0.843,1,77.40|1.05,300|50|1" --po
```
That means we disable the inner search. In this way, we will fallback to the way how MetaFlow pick an algorihm assignment.

#### Custom cost function 
If you want to use a costom cost function, you can edit `ops.cc`, the cost function is at the beginning of the file. Change it and re-compile.

### Reproduce The Results

All results in the paper are reproduce-able using the parameters mentioned above, except...

Except in table 2, the `MetaFlow Best Time` row, for this row, you have to download and compile the original [MetaFlow](https://github.com/jiazhihao/metaflow_sysml19) code, and measure the power manually. There is a script `manual_measure.sh` can help you sample the power periodly. Also make sure you change the parameter of MetaFlow to make it run long enough to make an accurate measurement of power.