# Installation on Ubuntu 22.04 LTS (Jammy Jellyfish)

**Warning**: This is a workaround from 2022-05-03. The nodejs package should be available soon.

Installation by the default commands `sudo apt-get install nodejs npm` ([source](https://wiki.ubuntuusers.de/Node.js/a/revision/995733/#Installation)) produced an error message:  
_Your distribution, identified as "jammy", is not currently supported_.

Possible workaround ([source](https://github.com/nodesource/distributions/issues/1379#issuecomment-1107656661)):

```bash
sudo curl -LO https://nodejs.org/dist/v18.0.0/node-v18.0.0-linux-x64.tar.xz
sudo tar -xvf node-v18.0.0-linux-x64.tar.xz
sudo cp -r node-v18.0.0-linux-x64/{bin,include,lib,share} /usr/
node --version  # v18.0.0
npm --version  # 8.6.0
```
Manually change npm's default directory ([source](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally)):

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
source ~/.profile
npm install -g gatsby-cli
```

Afterwards, Gatsby can be installed using ([source](https://www.gatsbyjs.com/docs/tutorial/part-0/#gatsby-cli)):

```bash
npm install -g gatsby-cli
gatsby --version  # Gatsby CLI version: 4.13.0
```

To install the required packages use `npm install`. (Maybe Resolve dependency errors afterwards.)

## Dependencies

```json
    "react": "^17.0.1",
    "react-dom": "^17.0.1",
```

```bash
npm update
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR! 
npm ERR! While resolving: dice-website@1.1.0
npm ERR! Found: react@17.0.2
npm ERR! node_modules/react
npm ERR!   react@"^17.0.1" from the root project
npm ERR! 
npm ERR! Could not resolve dependency:
npm ERR! peer react@"^0.14.x || ^15.x || ^16.x" from @mdx-js/tag@0.20.3
npm ERR! node_modules/@mdx-js/tag
npm ERR!   @mdx-js/tag@"^0.20.3" from the root project
npm ERR! 
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force, or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
npm ERR! 
npm ERR! See ~/.npm/eresolve-report.txt for a full report.

npm ERR! A complete log of this run can be found in:
npm ERR!     ~/.npm/_logs/2022-05-05T06_51_24_820Z-debug-0.log
```

```json
    "react": "^16.14.0",
    "react-dom": "^16.14.0",
```

```bash
npm update
[...]
npm audit fix
[...]
npm audit fix --force
```

Note: Probably relevant: https://www.gatsbyjs.com/docs/local-https/  
Added node option https://stackoverflow.com/a/69665354

```json
  "scripts": {
    "develop": "export NODE_OPTIONS=--openssl-legacy-provider; gatsby develop",
  },
```

Error: `You must provide the URL of lib/mappings.wasm`  
State: Probably best is to downgrade node (currently installed: v18.0.0) 


