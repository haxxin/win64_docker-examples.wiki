
# Research & Development

These notes represent the origin point that led directly to me creating this git repository! :-)

This page is being recovered from having been accidentally deleted. My brain still holds a fresh copy of this page and thus I am updating it as I find time and of course, memory recall. Excuse the mess in the mean time!

## Signal Chat

**IMPORTANT(JEFF):** This is a copy and paste of a conversation that took place on `2025-04-XX` between a friend and myself. It is more or less verbatim, in the order that it took place.

* it's because `cuda` on the `50` builds is based on `sm_120`, newest (windows) [](pytorch) only supports up to `sm_86` at its core

* So the nightly builds and `cuda-12.8` - via new nvidia cuda docker containers - prioritized matching the [](pytorch) work that had been done

* The [nvidia containers][10] - I've got a link somewhere. Nvidia press released instructions and links to each container and each git necessary for the code

* They rolled our a giant new [updated driver][0] for the gpus today


Fixes for the entire toolkit and cuda (for reference pytorch got their fix posted I think like a month ago?

https://www.docker.com/blog/stable-diffusion-and-docker-on-wsl2/

This is my planned instruction guide - I believe its the most cohesive and doesn't start randomly giving commands while jumping from Debian to ubuntu to arch commands (like the same damn copy links) - but I THINK following this directly after redoing the wsl2 install should check out

And THIS was why I almost screamed https://gitlab.com/nvidia/container-images/cuda/-/issues/158

The keys coupled with this info CUDA image container tags have a lifetime. The tags will be deleted Six Months after the last supported "Tesla Recommended Driver" has gone end-of-life OR a newer update release has been made for the same CUDA version.
"CUDA image" part on was a press release from nvidia a month ago

"Multi-arch image manifests are now LIVE for all supported CUDA container image versions

It is now possible to build CUDA container images for all supported architectures using Docker Buildkit in one step." this seemed like it was an important and I assume positive release as well from them
Not sure how difficult a multi-arch image manifest is but I'd imagine impressive. I think a lot of people were amazed they I guess instead of updating toolkit - decided to give the toolkit root out for people to create their own?

Which could seem lazy - but given that cuda is also huge intellectual property owned by nvidia - also seems pretty amazing when that is considered

### Overview of Images

Three flavors of images are provided:

- `base`: Includes the CUDA runtime (`cudart`)

- `runtime`: Builds on the base and includes the CUDA math libraries⁠, and NCCL⁠. A runtime image that also includes cuDNN⁠ is available.

- `devel`: Builds on the runtime and includes headers, development tools for building CUDA images. These images are particularly useful for multi-stage builds.

The `Dockerfiles` for the images are open-source and licensed under **3-clause BSD**. For more information see the **Supported Tags** section below.

### NVIDIA Container Toolkit

The NVIDIA Container Toolkit⁠ for Docker is required to run CUDA images.

For `CUDA 10.0`, `nvidia-docker2` -- `v2.1.0` or greater is recommended. It is also recommended to use `Docker 19.03`.

## related projects

- [GitHub: haxxin/vscode-server](https://github.com/haxxin/vscode-server.git)

- [GitHub: win64_docker-examples](https://github.com/haxxin/win64_docker-examples.git)

## reference documents

- [Docker Docs: Services with 1+ GPUs](https://docs.docker.com/compose/how-tos/gpu-support/#example-of-a-compose-file-for-running-a-service-with-access-to-1-gpu-device)

## foot notes

[0]: https://github.com/NVIDIA/nvidia-container-toolkit
[10]: https://hub.docker.com/r/nvidia/cuda
