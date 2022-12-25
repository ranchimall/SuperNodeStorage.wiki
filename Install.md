## Installation

### Pre-requisite
- [X] Nodejs `version >= 12.9` (`--lts` recommended)
- [ ] nvm *(optional)*
- [X] MySQL Server `version > 8.0`

### Download
Download the repository using git:
```
git clone https://github.com/ranchimall/SuperNodeStorage.git
```

### Install
Install using npm:
```
cd SuperNodeStorage
npm install
```
Finish the configuration when prompted, or later using 
```
npm run setup
```

### Configuration

#### General Configuration
If not finished during installation, or to re-configure use:
```
npm run configure
```
- **port**: Port of the server to run on
- **MySQL host**: Host of the MySQL server (default: ***localhost***)
- **Database name**: Database in which the data should be stored (`<database-name>`) (default: ***supernode***)
- **MySQL username**: Username for MySQL (`<sql-username>`)
- **MySQL password**: Password for MySQL (`<sql-password>`)

***Recommended*** *(optional)* Create and use a MySQL user instead of root. Remember to give access to the database to the user.

#### SQL user and database creation commands
Create database
```
CREATE DATABASE <database-name>;
```
To create a MySQL user and grant permissions
```
CREATE USER '<sql-username>'@'localhost' IDENTIFIED WITH mysql_native_password BY '<sql-password>';
GRANT ALL PRIVILEGES ON <database-name>.* TO '<sql-username>'@'localhost';
FLUSH PRIVILEGES;
```

#### Parameter Generation *(Optional)*
Open `args/gen-param.html` in a browser and download `param.json` to `SuperNodeStorage/args` directory.

*Note: `param.json` is used for controlled random values used by SecureRandom in Cryptography. If this step is skipped, `param-default.json` will be used as default parameter*

#### Set/Reset Node key password
If not set during installation, or to reset password, use:
```
npm run reset-password
```
- **private key**: Private key of the node
- **password**: Password to set for the node (`<password>`)

**Note**: Private key of the node is encrypted using the `<password>`. Thus use a ***strong*** password.

### More
For help or list of all commands, use
```
npm run help
```
Configure **Nginx** and **Certbot** if used.

*(Optional)* For bash script start, refer [here](bash_start)

## Starting the Server
After successful installation and configuration using the above steps, SuperNodeStorage can be started using:
```
npm start -- -PASSWORD=<password>
```