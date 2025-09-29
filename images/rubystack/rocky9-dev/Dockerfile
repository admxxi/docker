# syntax=docker/dockerfile:1.4

FROM --platform=arm64 rockylinux:9.3 AS runtime
ARG RUBY_PATH=/usr/local
ARG RUBY_VERSION=3.4.5
ARG RUBY_CONFIGURE_OPTS="--with-jemalloc --with-yjit"
ARG BUNDLER_VERSION

SHELL ["/bin/bash", "-c"]

RUN dnf -y install epel-release && \
    dnf -y groupinstall "Development Tools" && \
    dnf -y install \
        git autoconf make gcc pkgconfig readline-devel zlib-devel openssl-devel rustc \
        libffi-devel libxslt-devel libyaml bzip2 jemalloc-devel yaml-cpp-devel && \
    dnf clean all

RUN dnf -y install wget make gcc && \
    wget https://pyyaml.org/download/libyaml/yaml-0.2.5.tar.gz && \
    tar -xzf yaml-0.2.5.tar.gz && \
    cd yaml-0.2.5 && \
    ./configure --prefix=/usr && \
    make && make install && \
    cd .. && rm -rf yaml-0.2.5 yaml-0.2.5.tar.gz

RUN git clone https://github.com/rbenv/ruby-build.git /tmp/ruby-build && \
    CONFIGURE_OPTS="$RUBY_CONFIGURE_OPTS" /tmp/ruby-build/bin/ruby-build $RUBY_VERSION $RUBY_PATH && \
    rm -rf /tmp/ruby-build

ENV PATH=$RUBY_PATH/bin:$PATH
ENV BUNDLE_PATH=/home/rails
ENV BUNDLE_APP_CONFIG=/home/rails/.bundle
ENV GEM_HOME=/home/rails/.gem
ENV GEM_PATH=/home/rails/.gem
ENV PATH=$GEM_HOME/bin:$PATH
ENV LD_PRELOAD="/usr/lib64/libjemalloc.so.2"
ENV MALLOC_CONF="dirty_decay_ms:1000,narenas:2,background_thread:true,stats_print:false"

# Install system dependencies
RUN dnf -y module enable postgresql:16 && \
    dnf -y install postgresql-devel && \
    dnf clean all

# Install Node.js 22 from NodeSource
RUN dnf -y module install nodejs:22 && \
    dnf -y install nodejs && \
    dnf clean all

RUN npm install -g yarn

# Remove documentation, tests, and examples to save space
RUN rm -rf \
    $RUBY_PATH/share/doc \
    $RUBY_PATH/share/man \
    $RUBY_PATH/lib/ruby/gems/*/doc \
    /usr/share/doc \
    /usr/share/man \
    /usr/local/share/doc \
    /usr/local/share/man

# Create non-root user
RUN groupadd -r rails && useradd -r -g rails rails && \
    mkdir -p /app /home/rails/ruby && \
    chown -R rails:rails /app /home/rails  && \
    chmod -R 755 /app /home/rails

WORKDIR /app
