### Method 1 : update-alternatives
`update-alternatives --config python`  
`update-alternatives --install /usr/bin/python python /usr/bin/python3.8 1`  
`update-alternatives --remove python /usr/bin/python2.7`
  
If you didn't find the installation route, use this code.  
`whereis python3`
  
### Method 2 : alias
Add Alias  
`alias python=python3.8`  
Set permanently  
`echo "alias python=python3.8" >> ~/.bashrc`  
`source ~/.bashrc`
  
### Method 3 : conda
Create conda space with Python38 name of version 3.8.  
`conda create -n Python38 python=3.8`  
Run as activate $name  
`conda activate Python38`