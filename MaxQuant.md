## Prepare MaxQuant environment

Some help:
- http://www.coxdocs.org/doku.php?id=maxquant:common:download_and_installation
- https://atchen.me/research/2019/03/21/mq-linux.html

### Install Windows VM
- https://www.extremetech.com/computing/198427-how-to-install-windows-10-in-a-virtual-machine
- https://computingforgeeks.com/install-virtualbox-6-on-ubuntu-linux/


```
gpg --show-keys /etc/apt/trusted.gpg.d/oracle_vbox.gpg
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7B0FAB3A13B907435925D9C954422A4B98AB5139
```
### Install instructions:
- Download latest MaxQuant version: https://maxquant.org/download_asset/maxquant/latest
- Older versions: https://drive.google.com/drive/folders/1Ja9iaCQ6mM66VQEeaS36hqq77bnsmxQF
- Install dotnet (Ubuntu 20.04): https://abhisheksubbu.github.io/dotnet-core-install-ubuntu-20-04-lts/
- Install dotnet (Ubuntu 22.04): https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu#2204
  - BUT it will not install .Net 3.1 https://github.com/google/or-tools/issues/3276
- Create a param file: `/usr/bin/dotnet ~/Apps/MaxQuant_2.1.3.0/bin/MaxQuantCmd.exe - create new_mqpar.xml`

### Tutorial

- https://training.galaxyproject.org/training-material/topics/proteomics/tutorials/maxquant-label-free/tutorial.html
- Data: https://zenodo.org/record/3774452#.YvNQy2HMJH4


- Download FASTA reference: 
  - https://www.uniprot.org/help/downloads
  - https://www.uniprot.org/proteomes/UP000005640

