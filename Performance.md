### Benchmark

Benchmarking setup:

1. For each hardware configuration: Report hardware models, including: CPU, GPU, USB controller
2. For each software configuration: Report software versions, including: OS version (kernel version only if Linux), compiler version, API versions (OpenGL/CUDA/OpenCL if you can find it)
3. Build with `-DENABLE_CXX11=ON`
4. Set environment variable `export LIBFREENECT2_DETAILED_TIMING=1`.

Benchmarking cases:

1. CPU/TurboJPEG `Protonect -noviewer cpu` - The pure software pipeline
2. OpenGL/TurboJPEG `Protonect -noviewer gl` - The OpenGL default pipeline
3. Intel/OpenCL/VAAPI `Protonect -noviewer cl` - The Intel Beignet/VAAPI pipeline (Linux only)
4. Nvidia/OpenCL/VAAPI `Protonect -noviewer cl` - How poor does Nvidia support OpenCL?
5. Nvidia/CUDA/VAAPI `Protonect -noviewer cuda` - The Nvidia pipeline
6. CUDA/TegraJPEG `Protonect -noviewer cuda` - The Jetson TK1 pipeline

May use `-gpu=0` or `-gpu=1` to select GPU?

The page is work in progress.

### Platform acceleration of JPEG decoding

* VA-API (Intel, Linux): Good
* Intel Media SDK (Intel, Windows): possible to implement. mfx_mft_mjpgvd_64.dll 91CD2D6E-897B-4FA1-B0D7-51DC88010E0A Intel Hardware M-JPEG decoder MFT - it's probably an abstraction over DXVA/D3D11.
* VDPAU (Nvidia): No. Does not support JPEG at all.
* Tegra: In fact in all of Nvidia's products, only Tegra has hardware JPEG decoder (A separate tegra libjpeg decoder is being worked on).
* AMD implements JPEG decoder with OpenCL, but we don't want it to compete with depth decoding for resources. (I evaluated GPUJPEG, and it was not good.)
* Samsung's Exynos4 provides JPEG codec via v4l2, but this is for mobile devices.
* I looked at mpv and ffmpeg. They have no hardware acceleration for JPEG at all.
* Chromium uses VAAPI and V4L2.
* On Mac a new decoder is provided by @fran6co. (@fran6co: The mac decoder is not hardware accelerated yet, if they ever decide to do it my implementation is going to have it.)