## KALDI安裝過程記錄
### 安裝 CUDA
`sudo -i  `
`wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.0-28_amd64.deb`  
`dpkg -i cuda-repo-ubuntu1404_7.0-28_amd64.deb`  
`apt-get update`  
`apt-get install cuda`  
`echo /usr/local/cuda/lib64 > /etc/ld.so.conf.d/cuda.conf`  
`ldconfig`  