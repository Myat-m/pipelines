# Jenkins controller used as the executor node for PipelineB / PipelineC.
#
# The homework allows running the pipelines on the master, so this image is the
# controller *and* the executor: it carries the tools the pipelines need
# (Python 3.x, Doxygen, git, tar) plus the required Jenkins plugins.
#
#   docker build -t als-jenkins:latest docker/
#   docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home als-jenkins:latest

FROM jenkins/jenkins:2.492.1-lts-jdk21

LABEL org.opencontainers.image.title="ALS DevOps homework Jenkins" \
      org.opencontainers.image.description="Jenkins LTS with Doxygen and Python 3 for PipelineB/PipelineC" \
      org.opencontainers.image.source="https://github.com/Myat-m/pipelines"

# --- executor node tooling -------------------------------------------------
# Installed as root, then back to the unprivileged jenkins user.
USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        doxygen \
        graphviz \
        python3 \
        python3-pip \
        python3-venv \
        git \
        git-lfs \
        tar \
        gzip \
        ca-certificates \
    && git lfs install --system \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# The pipelines call "python3"; expose "python" as well for convenience.
RUN ln -sf /usr/bin/python3 /usr/local/bin/python

# --- Jenkins plugins -------------------------------------------------------
# Baked into the image so a fresh container can run the pipelines immediately.
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt --latest false

# Skip the "install suggested plugins" wizard: the plugins above are enough.
# Comment this out if you prefer to go through the setup wizard manually.
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false"

USER jenkins

# Sanity check at build time so a broken image fails here and not in a build.
RUN doxygen --version && python3 --version && git --version

EXPOSE 8080 50000
