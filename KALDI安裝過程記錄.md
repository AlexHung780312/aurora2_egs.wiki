## KALDI安裝過程記錄
### 安裝 CUDA
`sudo -i  `
`wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.0-28_amd64.deb`  
`dpkg -i cuda-repo-ubuntu1404_7.0-28_amd64.deb`  
`apt-get update`  
`apt-get install cuda`  
`echo /usr/local/cuda/lib64 > /etc/ld.so.conf.d/cuda.conf`  
`ldconfig`  
### 安裝 Intel Parallel Studio
到網站下載[Intel Parallel Studio(Linux版學生授權)](https://software.intel.com/en-us/qualify-for-free-software/student)  
註冊完後email會收到序號和下載軟體的連結，可以下載線上安裝或離線安裝版本。  
`tar xf parallel_studio_xe_2015_update3.tar   （可能是其他的檔名）`  
`cd parallel_studio_xe_2015_update3`  
`./install.sh`  
都選預設值，會將軟體安裝在/opt/intel目錄。  
##### 設定系統搜尋lib目錄  
`echo "/opt/intel/composerxe/lib/intel64" > /etc/ld.so.conf.d/intel.conf`  
`ldconfig`  
##### 若不安裝Intel parallel studio，可以參考網站[廖老師網站](https://220-135-252-130.hinet-ip.hinet.net/speechwiki/index.php/Kaldi#ATLAS)安裝ATLAS