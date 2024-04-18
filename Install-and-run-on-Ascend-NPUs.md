## Linux
Ascend CANN packages can only be installed on Linux.

Preparation: Before installing stable-diffusion-webui for NPU, you should make sure that have installed the right [CANN toolkit and kernels](https://www.hiascend.com/developer/download/community/result?module=cann).

#### Installation for latest version

Because the upstream don't fully accept the PR for using text-generation-webui with Ascend NPU backend. This is a temporary alternative by patch main branch. If this dosen't work, you can create [issue](https://github.com/oobabooga/text-generation-webui/issues) and i will update this patch.

1. create a file named `install_for_ascend.sh` as blow,
```shell
set -e
git clone https://github.com/oobabooga/text-generation-webui.git
cd text-genratioin-webui
git remote add patch https://github.com/wangshuai09/text-generation-webui.git
git fetch patch
git merge patch/npu_support_patch
bash start_linux.sh --listen --trust-remote-code
```
2. run `bash install_for_ascend.sh`

-------

Will continue to push this work into the upstream. Need more voices from users in upstream community.