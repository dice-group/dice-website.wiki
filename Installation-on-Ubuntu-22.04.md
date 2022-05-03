# Installation on Ubuntu 22.04 LTS (Jammy Jellyfish)

Installation by the default commands `sudo apt-get install nodejs npm` ([source](https://wiki.ubuntuusers.de/Node.js/a/revision/995733/#Installation)) produced an error message:  
_Your distribution, identified as "jammy", is not currently supported_.

Possible workaround ([source](https://github.com/nodesource/distributions/issues/1379#issuecomment-1107656661)):

```bash
sudo curl -LO https://nodejs.org/dist/v18.0.0/node-v18.0.0-linux-x64.tar.xz
sudo tar -xvf node-v18.0.0-linux-x64.tar.xz
sudo cp -r node-v18.0.0-linux-x64/{bin,include,lib,share} /usr/
node --version  # v18.0.0
```

Afterwards, Gatsby can be installed using ([source](https://www.gatsbyjs.com/docs/tutorial/part-0/#gatsby-cli)):

```bash
sudo npm install -g gatsby-cli
gatsby --version  # Gatsby CLI version: 4.13.0
```