# 使用 CentOS 7 作为基础镜像
FROM centos:7

# 备份原有的 repo 文件
RUN mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup

# 下载阿里云的 CentOS 7 repo 文件
RUN curl -o /etc/yum.repos.d/CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-7.repo

# 安装 EPEL 源，用于获取更新的软件包
RUN yum install -y epel-release

# 生成缓存
RUN yum makecache

# 安装必要的依赖
RUN yum update -y && \
    yum install -y \
    make \
    gcc \
    bzip2-devel \
    libffi-devel \
    zlib-devel \
    readline-devel \
    sqlite-devel \
    wget \
    curl \
    git \
    xz-devel \
    tk-devel \
    libuuid-devel \
    libnsl2-devel \
    patch \
    which \
    glibc-langpack-zh \
    perl \
    && \
    yum clean all

# 安装最新版 OpenSSL 1.1.1w (LTS 版本)
RUN cd /tmp && \
    wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz && \
    tar -xzf openssl-1.1.1w.tar.gz && \
    cd openssl-1.1.1w && \
    ./config --prefix=/usr/local/openssl --openssldir=/usr/local/openssl shared zlib && \
    make -j$(nproc) && \
    make install && \
    rm -rf /tmp/openssl-*

# 配置系统使用新 OpenSSL
ENV PATH=/usr/local/openssl/bin:$PATH
ENV LD_LIBRARY_PATH=/usr/local/openssl/lib:$LD_LIBRARY_PATH

# 生成中文语言环境
RUN localedef -c -f UTF-8 -i zh_CN zh_CN.UTF-8

# 设置环境变量
ENV LANG zh_CN.UTF-8
ENV LC_ALL zh_CN.UTF-8

# 安装 pyenv
RUN curl https://pyenv.run | bash

# 设置 pyenv 环境变量
ENV PYENV_ROOT="/root/.pyenv"
ENV PATH="$PYENV_ROOT/bin:$PYENV_ROOT/shims:$PATH"

# 创建启动脚本
RUN echo '#!/bin/bash' > /entrypoint.sh && \
    echo 'eval "$(pyenv init -)"' >> /entrypoint.sh && \
    echo 'eval "$(pyenv virtualenv-init -)"' >> /entrypoint.sh && \
    echo 'exec "$@"' >> /entrypoint.sh && \
    chmod +x /entrypoint.sh

# 设置编译 Python 时使用新安装的 OpenSSL
ENV PYTHON_CONFIGURE_OPTS="--with-openssl=/usr/local/openssl"

# 安装 Python 3.7.9 和 3.7.16
RUN /entrypoint.sh pyenv install 3.7.9
RUN /entrypoint.sh pyenv install 3.7.16
RUN /entrypoint.sh pyenv global 3.7.16

# 验证安装
RUN /entrypoint.sh python --version && \
    /entrypoint.sh python -c "import ssl; print(ssl.OPENSSL_VERSION)" && \
    /entrypoint.sh openssl version

# 设置启动脚本
ENTRYPOINT ["/entrypoint.sh"]