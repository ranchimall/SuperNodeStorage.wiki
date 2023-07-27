## Create start bash script (Optional)
Bash script can be created to start the node (if needed). Useful for adding to startup sequence using `systemctl` or `supervisord`.

Create the bash script file
```
touch bash_start.sh
nano bash_start.sh
```
***Note***: Filename starting with bash_start are added to git-ignore

Copy the following into the file:
- basic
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

- If adding for startup (supervisord)
```
#!/bin/sh

cd <path/to/repo/dir>/SuperNodeStorage/
PATH="<path/to/npm/>:$PATH"

current_date=$(date)
echo "\n---$current_date" >> log.txt

npm start -- -password=<password> --debug >> log.txt 2>&1
wait
```

`<path/to/repo/dir>` is the directory path to the SuperNodeStorage. Can be obtained using `pwd`

`<path/to/npm/>` is the path to bin directory for npm. Can be obtained using `whereis node` or `whereis npm`

example:
```
cd /home/user/SuperNodeStorage/
PATH="/usr/bin:$PATH"
```
```
cd /home/user/SuperNodeStorage/
PATH="/home/user/.nvm/versions/node/v18.12.1/bin:$PATH"
```

Add executable permission to the file
```
sudo chmod +x bash_start.sh
```
To start the node using bash script file
```
./bash_start.sh
```

Add the above command to `systemctl` or `supervisord` if needed.