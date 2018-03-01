# Supported OSes

While most common OSes are supported, [it seems gitlab.com only provides runners for Linux](https://gitlab.com/gitlab-org/gitlab-runner/issues/1176#note_36590784). If you want to build on other platforms, apparently you have to set up your own build infrastructure and link it to GL (also described in link).

# Docker
- Image can be specified at start of .gitlab-ci.yml e.g. image: [ruby:2.2](https://docs.gitlab.com/ce/ci/docker/using_docker_images.html#define-image-and-services-from-gitlab-ci-yml) or `debian:jessie`

# Reference
- [Gitlab CI Quick Start](https://gitlab.com/help/ci/quick_start/README)

# Further Research
- [Travis Glue Code](https://github.com/travis-ci/travis-build/blob/master/lib/travis/build/script/smalltalk.rb)
- [Peter Unhak YAML](https://gist.github.com/peteruhnak/dc25bde74711ac3dc985e0a14c805b57) and ["cleaner version"](https://github.com/hpi-swa/smalltalkCI/issues/262#issuecomment-305463998)
- [Peter's deployment script](https://www.peteruhnak.com/blog/2016/06/06/deploying-pharo-builds-from-travis-over-ssh/)
