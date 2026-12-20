FROM alexfalkowski/root:3.32

USER root
WORKDIR /usr/local/bin

COPY scripts/install-image-tool /usr/local/bin/install-image-tool
COPY scripts/install-go-tool /usr/local/bin/install-go-tool
COPY scripts/clean-go /usr/local/bin/clean-go
COPY k8s/scripts/install-image-tool.d/ /usr/local/lib/install-image-tool/
RUN chmod +x /usr/local/bin/install-image-tool \
  && chmod +x /usr/local/bin/install-go-tool \
  && chmod +x /usr/local/bin/clean-go \
  && install-image-tool vegeta 12.12.0 \
  && install-image-tool doctl 2.18.0 \
  && install-image-tool kubectl 1.37.0 \
  && install-image-tool kubescape 4.0.17 \
  && install-image-tool pulumi 3.282.0

USER circleci
WORKDIR /home/circleci/

# Install go tools.
RUN install-go-tool github.com/zegl/kube-score/cmd/kube-score 1.20.0 \
  && install-go-tool github.com/alexfalkowski/infraops/v2/cmd/events 2.669.0 \
  && clean-go
