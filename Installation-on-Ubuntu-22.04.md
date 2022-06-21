# Installation on Ubuntu 22.04 LTS (Jammy Jellyfish)

- Error with current version 18: "digital envelope routines::unsupported" (2022-06-21)
- The current online version uses node 14, see [build](https://github.com/dice-group/dice-website/blob/develop/.github/workflows/build.yml)
- [Installation instructions](https://github.com/nodesource/distributions/blob/master/README.md#installation-instructions), also Node.js v14.x
    - `curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -`
    - `sudo apt-get install -y nodejs`