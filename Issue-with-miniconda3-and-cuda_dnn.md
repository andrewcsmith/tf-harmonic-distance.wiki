Anything placed in `${CONDA_PREFIX}/etc/conda/activate_d` will execute when the environment is activated. These variables must be set for that to happen, but unfortunately they seem to overwrite the default compiler libraries rather than add to the path.

```sh
# ~/miniconda3/etc/conda/activate.d/env_vars.sh
CUDNN_PATH=$(dirname $(python -c "import nvidia.cudnn;print(nvidia.cudnn.__file__)"))
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$CONDA_PREFIX/lib/:$CUDNN_PATH/lib
```