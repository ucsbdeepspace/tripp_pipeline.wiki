As of 2022-04-19:
1. The definitive version of GPU-accelerated OIS is now stored in `/home/nebula/oisgpu`. From any venv, `pip install /home/nebula/oisgpu`.
2. `export LD_LIBRARY_PATH=/home/nebula/oisgpu/tools`
3. Steps 2 and 3 are as below, but `import oisgpu` and replace `ois.*` with `oisgpu.*`

How to use the AdaptiveBramich subtraction method, as of 2020-01-07:

1. Run `$ . /home/varun/oistest/bin/activate`. You should see an `(oistest)` before your prompt now. This is sourcing the Python virtual environment that contains our custom, modified version of OIS that includes a GPU-accelerated AdaptiveBramich.

2. Modify `subtract.py` to use the AdaptiveBramich method. Open `subtract/subtract.py` and look for this line:
```python
diff = ois.optimal_system(image=element.data, refimage=template, method='Bramich')
```
Change this to read
```python
diff = ois.optimal_system(image=element.data, refimage=template, method='AdaptiveBramich', poly_degree=2, gridshape=(3, 3))
```
Making the gridshape less than ~2x2 will break things badly by exhausting GPU memory --- I would recommend against this.

3. Run the pipeline as normal. It will still take longer than usual.

As of 2023-04-17:

1) I (Dharv) started a new branch to the codebase that focuses on accelerating Bramich using CUDA, it currently only has CUDA Acceleration for the Convolution step but eventually I will add a CUDA Acceleration for the Matrix Dot product as well; this should bring runtimes well within ~10 seconds per image.

2) For the nasty details; we are using (32x32) blocks and then calculating grid sizes based on this requirement. As for now, we need to use 32x32 blocks because nvidia caps out the maximum number of threads per block at 1024. Furthermore, if you would like to understand what the code is doing; basically we make blocks of pixels and pass them to the GPU and the GPU does convolutions on the tiny blocks instead of handling the giant image altogether. I have run several exhaustive tests and the difference between the two implementation are on the order 10**(-7) which can be chalked up to floating point arithmetic mistakes.

3) Another Benefit of this method is that we can scale the kernel size and not have it affect the runtime at all. This will allow us to use as big a kernel as we'd like. Currently OIS uses 11x11 because thats the largest kernel you can support before facing drastic slowdowns. But now due to this convolution and dot product acceleration, we can choose as large a kernel as we want (under 32x32). A larger kernel basically helps us pinpoint psfs more accurately and will lead to a subtraction that has less artifacts.
4) The Tensordot product is by far what ends up taking the most time; once we accelerate that the pipeline should take less than ~10 seconds per image for Bramich.

This Branch is still under development and should not be pulled into main, I will do so when appropriate. In the meantime if someone would want to play with it; you can download the branch and copy the /venv/sdi_pipeline/sdi/ois_cp.py to /venv/lib/python3.9/site_packages/ois.py. This will replace the regular ois with the 'GPU ois' and you can continue using the pipeline as normal. In the future when we pull into main, this will be done automatically using setup.py