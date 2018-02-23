# Supported OSes

While most common OSes are supported, [it seems gitlab.com only provides runners for Linux](https://gitlab.com/gitlab-org/gitlab-runner/issues/1176#note_36590784). If you want to build on other platforms, apparently you have to set up your own build infrastructure and link it to GL (also described in link).

# Docker
- Image can be specified at start of .gitlab-ci.yml e.g. image: [ruby:2.2](https://docs.gitlab.com/ce/ci/docker/using_docker_images.html#define-image-and-services-from-gitlab-ci-yml) or `debian:jessie`

# Reference
- [Gitlab CI Quick Start](https://gitlab.com/help/ci/quick_start/README)