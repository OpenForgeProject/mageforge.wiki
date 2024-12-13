## Local DEV + Magento Demostore

- Make sure you have [DDEV](https://ddev.readthedocs.io/en/stable/users/install/ddev-installation/) installed.
- To clone this repository, use the command `git clone -b develop git@github.com:OpenForgeProject/mageforge.git` to checkout the develop branch.
- Navigate to the cloned directory by running `cd mageforge`.
- Start DDEV by running `ddev start`.
- Install Magento 2 by running `ddev install-magento`.

Congratulations! You are now running a local development environment for Magento 2.

--- 

## Installation in projects

```
# add repository
composer config repositories.mageforge vcs https://github.com/OpenForgeProject/mageforge.git

# require module
composer require openforgeproject/mageforge:dev-main --prefer-source

# enable module
bin/magento setup:upgrade
```