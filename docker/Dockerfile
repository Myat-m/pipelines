# Jenkins controller used as the executor node for PipelineB / PipelineC.
#
# The homework allows running the pipelines on the master, so this image is the
# controller *and* the executor: it carries the tools the pipelines need
# (Python 3.x, Doxygen, git, tar) plus the required Jenkins plugins.
#
#   docker build -t als-jenkins:latest docker/
#   docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home als-jenkins:latest

# Pinned to a specific LTS for reproducible builds. When bumping, keep it recent
# enough for the plugins in plugins.txt -- jenkins-plugin-cli resolves the latest
# plugin releases, and those declare a minimum Jenkins version.
FROM jenkins/jenkins:2.568.2-lts-jdk21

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

# --- corporate TLS-interception CA (optional) -------------------------------
# On a network with an HTTPS-inspecting proxy, the container is handed
# certificates signed by the proxy's own CA, which nothing in the image trusts.
# That breaks jenkins-plugin-cli ("PKIX path building failed") and, later, the
# pipelines' git clone of repoA/repoC over HTTPS.
#
# Drop the proxy's root CA as a PEM file into docker/certs/*.crt to fix both:
# Debian's trust store covers git/curl/python, the JVM keystore covers Jenkins.
# The directory is committed empty, so builds on a clean network are unaffected.
COPY certs/ /usr/local/share/ca-certificates/
RUN update-ca-certificates \
    && for crt in /usr/local/share/ca-certificates/*.crt; do \
           [ -e "${crt}" ] || continue; \
           keytool -importcert -noprompt -trustcacerts \
               -alias "corp-$(basename "${crt}" .crt)" \
               -file "${crt}" \
               -keystore "${JAVA_HOME}/lib/security/cacerts" \
               -storepass changeit; \
       done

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
