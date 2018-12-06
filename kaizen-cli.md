## Install

```
$ npm install -g kaizen-cli
```

## Usage
```
$ kaizen
```

## Command
```
CLI

config ........................ Configure KAIZEN  
create ........................ Create new KAIZEN project  
install ....................... Install a KAIZEN project from GitHub   
deploy ........................ Deploy a KAIZEN project  
info .......................... Display information about the project  
plugins ....................... Plugin management for KAIZEN  
plugins install ............... Install and add a plugin to your project  
plugins uninstall ............. Uninstall and remove a plugin from your project  
plugins list .................. Lists all available plugins  
faucet ........................ Get testnet token

Smart Contract (Alpha)
* The KAIZEN Smart Contract is currently in experimental alpha.

contracts ..................... Contract management for KAIZEN
contracts deploy .............. Deploy smart contract

Blockchain Explorer (Alpha)
* The KAIZEN Blockchain explorer is currently in experimental alpha.

explore ....................... Blockchain explorer management for KAIZEN
explore txresult .............. Get transaction result
explore balance ............... Get account balance

Platform (Alpha)
* The KAIZEN Platform is currently in experimental alpha.

login ......................... Login or sign up for the KAIZEN Platform
logout ........................ Logout from the KAIZEN Platform

Plugins
NKN, Bluzelle, NOIA, Portal
```

## Command

Create project
```
kaizen create --template <TEMPLATE> --name <NAME>
```

Install project
```
kaizen install --url <GITHUB_PATH>
```

Deploy project
```
kaizen deploy
```

Info project
```
kaizen info
```