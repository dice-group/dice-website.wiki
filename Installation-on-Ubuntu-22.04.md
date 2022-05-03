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
