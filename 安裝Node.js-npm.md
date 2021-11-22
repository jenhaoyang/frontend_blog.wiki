安裝Node.js  yarn  
```
cd ~
curl -sL https://deb.nodesource.com/setup_16.x -o nodesource_setup.sh #設定版本setup_16.x改成需要的版本!!
nano nodesource_setup.sh #檢查版本
sudo bash nodesource_setup.sh
sudo apt install nodejs
node -v
```

安裝yarn
```
sudo npm install -g yarn
```


安裝nvm  
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```
參考:  
https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04  
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-the-yarn-package-manager-for-node-js  
https://github.com/nvm-sh/nvm#install--update-script  