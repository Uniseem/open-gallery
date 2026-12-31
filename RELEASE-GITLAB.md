# 发版

在[个人 GitLab](https://gitlab.anylocate.cc/anylocate/open-gallery/-/pipelines/new) 选择 `main`，设置 `RELEASE_TAG` 为本次版本标签。推送受保护的版本标签也会启动发版。使用同一提交构建。日常推送不发版。

## 容器镜像

- ghcr.io/uniseem/open-gallery（linux/amd64,linux/arm64）。可用 IMAGE_OVERRIDE_GALLERY 指定有权限的目标。

## 构建条件

- 默认生成 OCI 归档。需要推送时，在个人 GitLab 设置受保护的 GHCR_USER 和 GHCR_TOKEN，将令牌设为掩码，发版流水线传 PUSH_IMAGES=1。
- 归档较大时，作业把成品按 48 MiB 分片保存到本项目 Generic Packages 的 ci-delivery/<作业 ID>。下载作业归档中的 parts.sha256，按序下载并校验各分片，连接后解开 tar.gz。小文件直接保留在作业归档里。
