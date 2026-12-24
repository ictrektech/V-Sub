# V-Sub VOS delivery

App ID: `com.ictrek.v-sub`. Browser prefix: `/app/com.ictrek.v-sub/`. Backend: `v-sub-backend:7090`, host port `22703`. The unified V-Scheduler application supplies the required model gateway. Existing `v-router` DNS and API aliases remain compatible. Packaging resolves the Scheduler dependency from its current published Release or App Store record and stops if verification fails.

The application preserves the upstream Next.js renderer and Electron background engine. A browser preload transport replaces IPC, file dialogs and the media protocol. Each verified OIDC subject owns a separate background process, storage directory and unprivileged OS UID. V-Scheduler credentials and VOS access tokens never persist in app settings. The original assistant remains available; Electron window screenshot capture is unavailable in the browser transport. Installed native models register as private V-Scheduler services; native engines execute the same code as desktop tasks.

Build on matching Linux hosts after synchronizing local source to `~/dev/repos/V-Sub`; keep logs under `~/dev/build/v-sub`. Build scripts run on that host without SSH or Git.

```bash
bash docker/build_image.sh --sheet AMD_with_mxn100 --build-only
# After runtime verification and code push:
bash docker/build_image.sh --sheet AMD_with_mxn100 --publish-only
# ARM equivalent:
bash docker/build_image.sh --sheet ARM_without_cuda --build-only
bash docker/build_image.sh --sheet ARM_without_cuda --publish-only
```

Each profile has its own image and Feishu sheet:

| Profile | Feishu sheet | Tag prefix | Native sherpa runtime |
| --- | --- | --- | --- |
| amd | AMD_with_mxn100 | amd | CPU |
| amd-cuda | AMD_with_cuda | amd_cu128 | CUDA 12, ORT 1.28.2 |
| arm | ARM_without_cuda (also SOPHON_bm1688) | arm | CPU |
| arm-cuda | ARM_with_cuda | arm_cu130 | CUDA 13, ORT 1.27.0 |
| l4t | l4t | l4t | CUDA 12, ORT 1.18.1 |
| thor | thor_spark | thor | CUDA 13, ORT 1.27.0 |

Tags use `prefix_YYYYMMDD`. Build and publish CPU images first. GPU builds reuse the corresponding published V-Voice image from Feishu, including its specialized sherpa-onnx 1.13.8 wheel libraries. The matching Node addon is compiled against that wheel's C API. The build checks CUDA/ORT version strings; incompatible wheels fail the build. The build fetches the pinned v1.13.8 source archive under `~/dev/build/v-sub`; optionally reuse a complete source tree through `SHERPA_SOURCE_DIR`. No Git runs on build machines. Source archives and native release downloads try ghfast.top and gh-proxy.com before GitHub. L4T Paraformer retains V-Voice's CPU compatibility fallback; other supported sherpa models use CUDA.

Use the same build/publish commands with the explicit GPU sheet, for example `bash docker/build_image.sh --sheet thor_spark --build-only`. All records use the `v-sub` component column in the canonical Feishu spreadsheet.

For changes confined to `vos/`, `--gateway-only` updates the verified existing profile image without rebuilding the renderer or native libraries; the normal build remains a complete source build.

After code delivery, image push and Feishu verification, run locally:

```bash
./ictrek.app/scripts/update_version.sh patch
```

CI publishes the rendered `v_sub_<version>_pull.tar`, creates the public version tag and uploads to VOS App Store. Keep upstream desktop versioning separate from `ictrek.app/VERSION`.

## VOS offline startup / 离线启动

离线启动需要本机已缓存所选平台的镜像，且原存储已挂载并可写。应用会自动重建临时运行目录。请保留数据中的隐藏文件 .vos-volume-id。若日志出现 VOS storage not ready，请恢复原存储和标记后重新启用应用。离线时依赖外网的功能仍需联网。API、端口和认证方式保持不变。 首次启动中断后，若数据目录里只有空的 .vos-volume-id，且独立校验文件尚未生成，应用会在下次启动时自动恢复。若已有其他数据或校验文件不匹配，请保留现场并核对原存储卷，切勿删除标记。

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.

## Store publication via Console

After the GitHub release, the separate `appstore` job uses V-Scheduler's pinned publisher. Restrict the `vos-appstore` environment to the trusted release branch and this app's trigger tags. Set the direct asset manager origin `VOS_APPSTORE_URL` (scheme, host and port only) and the Console login `VOS_CONSOLE_USERNAME` and `VOS_CONSOLE_PASSWORD` in that environment.

The job verifies the GitHub digest and manifest ID `com.ictrek.v-sub`, publishes to `apps-prod` on `stable` via OIDC, then checks the version and downloaded bytes. If publication fails, check the store before retrying only the failed job. Existing versions are never overwritten.

## Immediate VOS publication

The release workflow submits the release digest to the central publisher and waits for the stable download to match the packaged bytes. Check the appstore job for the delivery link. If it fails, retry the failed job for the same release. Developers need no local dispatch credentials or central repository access.
