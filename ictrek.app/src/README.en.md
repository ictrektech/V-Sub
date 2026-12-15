# V-Sub __APP_VERSION__

When upgrading, keep the app storage and select the canonical Profile for the current backend. Map `amd` to `amd-cpu`, `arm` to `arm-cpu` and `l4t` to `jetson-orin`. Map `thor` to `jetson-thor` or `dgx-spark` according to the device. If it only advertises the legacy `thor-spark` identifier, select `jetson-thor`. Submit the new `profiles` explicitly for API upgrades. Select the matching old Profile when rolling back. Inference API requests stay the same.

In VOS, open **Application Management → App Drawer → V-Sub → API documentation**.

Subtitle transcription, translation, proofreading, dubbing, composition and media export in a VOS browser app, preserving SmartSub's workflows and local engine management.

VOS OIDC Fastpath verifies the account. V-Scheduler automatically supplies available ASR/TTS models, including V-Voice and configured standard cloud audio endpoints. V-Voice voices are fetched per model; standard cloud endpoints without a voice catalog use the standard OpenAI voice list.

Upload or drop files in the browser. Files, settings, tasks and local models are isolated by verified VOS account and OS identity. Exports are downloaded through the browser. Ready local ASR/TTS models are discovered privately by V-Scheduler; V-Sub refreshes its local catalog every 30 seconds. ZipVoice is discoverable once its model and user reference voices are ready.

CPU profiles run native local CPU engines. AMD CUDA, ARM CUDA, Jetson/L4T and Thor profiles reuse V-Voice’s specialized sherpa-onnx GPU wheels and matching CUDA/ONNX Runtime libraries. L4T Paraformer uses the same CPU compatibility fallback as V-Voice. The ARM whisper.cpp addon is built from source. Engine availability reflects the actual installed runtime.

Choose Follow VOS, Simplified Chinese, Traditional Chinese or English without reloading or losing form contents. Manual language preferences belong only to V-Sub. The V-Scheduler link in the top bar opens the model and scheduling page, and About shows the app version, profile, inference runtime and current model gateway.

## Shared local models

Install Model Hub first and use its shared directory for `MODEL_HUB_SHARED_MODELS_PATH`. Model Hub downloads compatible weights from ModelScope, including missing packages mirrored under vivibit. Weights are mounted read-only. Removing a model here detaches the current account; global disk cleanup belongs to Model Hub. Personal voices and tasks remain isolated. Existing files remain usable; downloading again switches to shared weights and retains a legacy backup.

The GPU panel separates bundled sherpa-onnx runtimes from optional whisper.cpp plugins. Missing nvcc does not imply missing CUDA runtime libraries or a required host-driver upgrade.

Model Hub permission fix: V-Sub mounts only `<MODEL_HUB_SHARED_MODELS_PATH>/export` read-only, rather than the restricted storage root. A completed model with inaccessible or missing files is reported as a mount/permission error and never triggers a full forced re-download. Existing downloaded weights are reused after updating the package.

Local ASR/TTS models are refreshed every 30 seconds and discovered privately by V-Scheduler using the current VOS identity. V-Sub no longer sends registration, lease renewal or unregister requests. Missing services or inactive user runtimes are normal empty discovery states.

On VOS with Traefik v3, opening the app root directly in a browser redirects to its VOS page. Embedded pages and API requests use their existing routes.

## Offline startup and storage

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.
