# Ubuntu 16.04 + NVIDIA GT635M dual display card + build Caffe
1. 用deb版nvidia驱动，不要用run
2. 需要自己编译Opencv，apt-get的opencv版本不对，在编译caffe的时候会有问题.不要用原始的opencv source code，可以从https://github.com/jayrambhia/Install-OpenCV 来build opencv。如果ippicv下载失败，可以先手动下载。 make命令可以改为cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D WITH_QT=ON -D WITH_OPENGL=ON -D WITH_CUBLAS=ON -D WITH_OPENMP=ON -DCUDA_NVCC_FLAGS="-D_FORCE_INCLINES" ..
3. cuDNN不是所有的显卡都支持。我的635m显卡不能支持cudnn3.0，在运行caffe的时候会报错，需要在buildcaffe的时候关掉cudnn的flag
4. build cuda sample的时候报错，需要在makefile里面添加-L/usr/local/nvidia-VERSION
5. build opencv with error "undefined reference to GOMP_PARALLEL". add WITH_OPENMP=ON.
6. 不要用make来build caffe，因为ubuntu 16的gcc版本是5.4，会出现error。参考https://github.com/BVLC/caffe/issues/4919， 用cmake来build caffe。
