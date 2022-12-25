## Create start bash script (Optional)
Bash script can be created to start the node (if needed). Useful for adding to startup sequence using `systemctl` or `supervisord`.

Create the bash script file
```
touch bash_start.sh
nano bash_start.sh
```
Copy the following into the file:
```
#!/bin/sh

current_date=$(date)
echo "\n---$current_date" >> log.txt

npm start -- -password=<password> --debug >> log.txt 2>&1
wait
```
- if using nvm,
```
#!/bin/sh

current_date=$(date)
echo "\n---$current_date" >> log.txt

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm

nvm use --lts

npm start -- -password=<password> --debug >> log.txt 2>&1
wait
```
***Note***: Filename starting with bash_start are added to git-ignore

Add executable permission to the file
```
sudo chmod +x bash_start.sh
```
To start the node using bash script file
```
./bash_start.sh
```

Add the above command to `systemctl` or `supervisord` if needed.