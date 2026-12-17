### APT

**Add the Intel oneAPI Repository**

If you have not installed Intel® oneAPI Toolkits or components previously, configure your package managers to use Intel repositories:

1. (Optional) Switch to any directory with write access. This example uses /tmp:

   ```plain
   cd /tmp
   ```

2. Download the Intel repository public key. Use wget:

   ```plain
   wget https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
   ```

3. Add the public key to your apt keyring:

   ```plain
   sudo apt-key add GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
   ```

4. (Optional) Remove the public key file, since this is no longer required:

   ```plain
   rm GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB
   ```

5. Configure the APT client to use the Intel repository:

   ```plain
   echo "deb https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
   ```

   If the add-apt-repository utility is installed, run this command instead:

   ```
   sudo add-apt-repository "deb https://apt.repos.intel.com/oneapi all main"
   ```

**Install the VTune Profiler Package**

1. Update the APT package lists:

   ```plain
   sudo apt update
   ```

2. Install the VTune Profiler standalone package:

   ```plain
   sudo apt install intel-oneapi-vtune
   ```



这个错误通常是 **Intel oneAPI APT 仓库的 GPG 公钥没有正确配置，或者旧的密钥配置没有关联到仓库**。

Intel 官方目前推荐使用 `/usr/share/keyrings/oneapi-archive-keyring.gpg`，通过 `signed-by` 指定仓库签名密钥，而不是使用已经废弃的 `apt-key`。

Intel+1





config intel repo

## **1. 下载 Intel 官方 GPG 公钥**

```
sudo mkdir -p /usr/share/keyrings

curl -fsSL \
  https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null
```

检查密钥文件：

```
ls -lh /usr/share/keyrings/oneapi-archive-keyring.gpg

gpg --show-keys /usr/share/keyrings/oneapi-archive-keyring.gpg
```

## **2. 重新配置 Intel oneAPI 软件源**

先删除旧配置，避免重复：

```
sudo rm -f /etc/apt/sources.list.d/oneAPI.list
```

创建新配置：

```
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" \
  | sudo tee /etc/apt/sources.list.d/oneAPI.list
```

## **3. 更新 APT**

```
sudo apt clean
sudo apt update
```

如果配置正确，应该能够正常获取：

```
https://apt.repos.intel.com/oneapi all InRelease
```

## **4. 如果仍然报错**

执行：

```
sudo apt update 2>&1 | grep -A5 -B2 -i intel
```

重点检查是否出现：

- `NO_PUBKEY`：缺少对应公钥。
- `EXPKEYSIG`：签名密钥过期或不再有效。
- `BADSIG`：签名验证失败。
- `Malformed MPI`：OpenPGP 签名格式解析失败。

另外，可以检查 Intel 仓库配置是否正确：

```
grep -R "apt.repos.intel.com" \
    /etc/apt/sources.list \
    /etc/apt/sources.list.d/
```

**特别注意：** 不要使用 `trusted=yes` 或 `--allow-unauthenticated` 绕过签名验证。

参考：[Intel 官方 oneAPI APT 安装指南（2026.2）](https://www.intel.com/content/www/us/en/docs/oneapi-toolkit/installation-guide-linux/latest/install-oneapi-toolkit-with-apt.html?utm_source=chatgpt.com)。

如果上述步骤仍然失败，把 `sudo apt update` 中 Intel 对应的完整 GPG 错误贴出来，我可以进一步判断是公钥问题还是 Intel 仓库签名兼容性问题。



