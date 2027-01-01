# 发版

在[个人 Gitea](https://gitea.anylocate.cc/anylocate/open-gallery/actions) 选择 `main`，设置 `release_tag` 为本次版本标签。推送受保护的版本标签也会启动发版。使用同一提交构建。日常推送不发版。

## 容器镜像

- ghcr.io/uniseem/open-gallery（linux/amd64,linux/arm64）。可用 IMAGE_OVERRIDE_GALLERY 指定有权限的目标。

## 构建条件

- 默认生成 OCI 归档。需要推送时，在个人 Gitea 设置 Actions Secrets 中的 GHCR_USER 和 GHCR_TOKEN，将令牌设为掩码，发版流水线传 push_images=1。

使用 Release 工作流。核对归档内的 commit、tag 和 sha256 后解开 bundle.tar.gz，发版产物保留 14 天。仅在明确授权时填写推送开关或手动发布作业名。
