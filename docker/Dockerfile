FROM nvidia/cuda:12.8.1-devel-ubuntu24.04

ARG USER_ID=1000
ARG GROUP_ID=1000
ARG USER_NAME=ubuntu

ENV DEBIAN_FRONTEND=noninteractive
ENV CUDA_HOME=/usr/local/cuda-12.8
ENV CUDA_VERSION=12.8
ENV CUDA_ARCH=86
ENV TORCH_CUDA_ARCH_LIST=8.6
ENV RERUN_VERSION=0.25.1
ENV ASAN_OPTIONS=protect_shadow_gap=0
ENV PATH=/usr/local/cuda-12.8/bin:/usr/local/bin:${PATH}
ENV LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:${LD_LIBRARY_PATH}
ENV CPLUS_INCLUDE_PATH=/usr/local/cuda-12.8/targets/x86_64-linux/include
ENV LIBRARY_PATH=/usr/local/cuda-12.8/targets/x86_64-linux/lib
ENV MISE_TRUSTED_CONFIG_PATHS=/workspace

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    g++-14 \
    gcc-14 \
    gcc-9 \
    g++-9 \
    git \
    libatlas-base-dev \
    libboost-all-dev \
    libeigen3-dev \
    libgflags-dev \
    libgoogle-glog-dev \
    libjpeg-turbo8-dev \
    liblapack-dev \
    libopenblas-dev \
    libpng-dev \
    libssl-dev \
    libtbb-dev \
    libyaml-cpp-dev \
    ninja-build \
    sudo \
    unzip \
    wget \
  && if apt-cache show libcudnn9-cuda-12 >/dev/null 2>&1; then \
       apt-get install -y --no-install-recommends libcudnn9-cuda-12; \
     elif apt-cache show cudnn9-cuda-12 >/dev/null 2>&1; then \
       apt-get install -y --no-install-recommends cudnn9-cuda-12; \
     fi \
  && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://mise.run \
  | MISE_INSTALL_PATH=/usr/local/bin/mise MISE_INSTALL_EXT=tar.gz MISE_INSTALL_HELP=0 sh

RUN if ! getent group "${GROUP_ID}" >/dev/null; then \
      groupadd --gid "${GROUP_ID}" "${USER_NAME}"; \
    fi \
  && if ! id -u "${USER_NAME}" >/dev/null 2>&1; then \
      useradd --uid "${USER_ID}" --gid "${GROUP_ID}" --create-home --shell /bin/bash "${USER_NAME}"; \
    fi \
  && printf '%s ALL=(root) NOPASSWD:ALL\n' "${USER_NAME}" > "/etc/sudoers.d/${USER_NAME}" \
  && chmod 0440 "/etc/sudoers.d/${USER_NAME}"

USER ${USER_NAME}
WORKDIR /workspace

CMD ["/bin/bash"]
