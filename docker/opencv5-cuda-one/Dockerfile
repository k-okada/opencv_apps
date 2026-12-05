# ROS One (ROS 1 on Ubuntu 24.04, https://ros.packages.techfak.net) with OpenCV 5 and opencv_contrib built with CUDA and
# cuDNN, and opencv_apps built with them, for use_cuda:=true cuda_image:=opencv_apps:opencv5-cuda-one of the launch files
# of the dnn nodes of ROS 1 whose models need OpenCV 5 (e.g. LaMa of dnn_inpainting); from the top of opencv_apps:
#   docker build -f docker/opencv5-cuda-one/Dockerfile -t opencv_apps:opencv5-cuda-one .
# The host needs the NVIDIA driver of CUDA 12.8 or later and the NVIDIA Container Toolkit. CUDA_ARCH_BIN is the
# compute capabilities of the GPUs (e.g. 8.9 of RTX 40 series), fewer for a shorter build (about an hour). OpenCV is
# built as in docker/opencv5-cuda (the image of ROS 2, which is on Ubuntu 26.04 and CUDA 13), and the rest as in
# docker/cuda-one. With OpenCV 5.1, its new engine runs a model on CUDA only if all the layers of the model have CUDA,
# otherwise on the CPU.
FROM nvidia/cuda:12.8.1-cudnn-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential cmake ninja-build git curl ca-certificates gnupg lsb-release \
      libcurl4-openssl-dev libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev \
      libgtk-3-dev python3-numpy python3-dev libboost-python-dev \
    && rm -rf /var/lib/apt/lists/*

# OpenCV and opencv_contrib with CUDA and cuDNN for cv::dnn; the CUDA image processing modules of opencv_contrib are
# not used by opencv_apps and skipped
ARG OPENCV_VERSION=5.1.0
ARG CUDA_ARCH_BIN="7.5;8.6;8.9;9.0"
RUN git clone --depth 1 -b ${OPENCV_VERSION} https://github.com/opencv/opencv.git /src/opencv \
    && git clone --depth 1 -b ${OPENCV_VERSION} https://github.com/opencv/opencv_contrib.git /src/opencv_contrib \
    && cmake -S /src/opencv -B /src/opencv/build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/opencv \
      -DOPENCV_EXTRA_MODULES_PATH=/src/opencv_contrib/modules \
      -DWITH_CUDA=ON -DWITH_CUDNN=ON -DOPENCV_DNN_CUDA=ON -DCUDA_ARCH_BIN=${CUDA_ARCH_BIN} -DCUDA_ARCH_PTX= \
      -DBUILD_opencv_cudaarithm=OFF -DBUILD_opencv_cudabgsegm=OFF -DBUILD_opencv_cudacodec=OFF \
      -DBUILD_opencv_cudafeatures2d=OFF -DBUILD_opencv_cudafilters=OFF -DBUILD_opencv_cudaimgproc=OFF \
      -DBUILD_opencv_cudalegacy=OFF -DBUILD_opencv_cudaobjdetect=OFF -DBUILD_opencv_cudaoptflow=OFF \
      -DBUILD_opencv_cudastereo=OFF -DBUILD_opencv_cudawarping=OFF -DBUILD_opencv_gapi=OFF \
      -DBUILD_TESTS=OFF -DBUILD_PERF_TESTS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_opencv_python3=OFF -DBUILD_JAVA=OFF \
    && cmake --build /src/opencv/build \
    && cmake --install /src/opencv/build \
    && rm -rf /src/opencv /src/opencv_contrib
ENV LD_LIBRARY_PATH=/opt/opencv/lib

# ROS One, the dependencies of opencv_apps of ROS 1 but cv_bridge (and the OpenCV of Ubuntu)
RUN curl -sSL https://ros.packages.techfak.net/gpg.key -o /etc/apt/keyrings/ros-one-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/ros-one-keyring.gpg] https://ros.packages.techfak.net $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros1.list \
    && apt-get update && apt-get install -y --no-install-recommends \
      ros-one-ros-base ros-one-catkin python3-catkin-tools \
      ros-one-dynamic-reconfigure ros-one-image-transport ros-one-nodelet ros-one-class-loader \
      ros-one-message-generation ros-one-message-runtime ros-one-geometry-msgs ros-one-nav-msgs ros-one-sensor-msgs \
      ros-one-std-msgs ros-one-std-srvs ros-one-tf2-ros ros-one-vision-msgs ros-one-visualization-msgs \
    && rm -rf /var/lib/apt/lists/*

# cv_bridge (vision_opencv of noetic, as ROS One) built with the OpenCV 5 above (the binary one links the OpenCV 4.6
# of Ubuntu), and opencv_apps, in the install space /ws/install (scripts/run_in_docker); cv_bridge of noetic looks for
# OpenCV 4 or 3 and includes the headers of the C API (types_c.h), which OpenCV 5 removed
ARG VISION_OPENCV_VERSION=noetic
RUN mkdir -p /ws/src && git clone --depth 1 -b ${VISION_OPENCV_VERSION} https://github.com/ros-perception/vision_opencv.git /ws/src/vision_opencv \
    && touch /ws/src/vision_opencv/image_geometry/CATKIN_IGNORE /ws/src/vision_opencv/vision_opencv/CATKIN_IGNORE \
    && cd /ws/src/vision_opencv/cv_bridge \
    && sed -i 's/^find_package(OpenCV 4 QUIET)/find_package(OpenCV 5 QUIET)\nif(OpenCV_FOUND)\n  set(_opencv_version 5)\nelse()\n  find_package(OpenCV 4 QUIET)\nendif()/' CMakeLists.txt \
    && sed -i -E 's@^#include [<"](opencv2/(imgproc|core)/types_c\.h)[>"]@#if __has_include(<\1>)\n#include <\1>\n#endif@' \
      include/cv_bridge/cv_bridge.h src/module_opencv4.cpp \
    && . /opt/ros/one/setup.sh && cd /ws \
    && catkin config --install --install-space /ws/install --extend /opt/ros/one \
      --cmake-args -DCMAKE_BUILD_TYPE=Release -DCATKIN_ENABLE_TESTING=OFF -DOpenCV_DIR=/opt/opencv/lib/cmake/opencv5 \
    && catkin build --no-status cv_bridge
COPY . /ws/src/opencv_apps
RUN . /opt/ros/one/setup.sh && cd /ws && catkin build --no-status opencv_apps && rm -rf /ws/build /ws/logs
WORKDIR /ws
