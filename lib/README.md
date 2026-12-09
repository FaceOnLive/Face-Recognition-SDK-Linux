# Runtime libraries

Download the runtime archive from the Releases page of this repository and extract it so the files sit **directly** in `cpu/`, not in a subfolder.

Expected files (CPU, recognition-only):

- `libFaceEngine.so`
- `libfacerec.so`
- `libonnxruntime.so`, `libonnxruntime_providers_shared.so`
- `facesdk_models.dat`

Then `./run.sh` or `docker compose up --build`.
