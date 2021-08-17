### Method 1
`update-alternatives --config python`  
`update-alternatives --install /usr/bin/python python /usr/local/bin/python3.8 1`  
  
If you didn't find the installation route, use this code.  
`whereis python3`
  
### Method 2
`alias python=python3.8`  
`echo "alias python=python3.8" >> ~/.bashrc`  
`source ~/.bashrc`