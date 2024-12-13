## Installation to test in projects

```
# add repository
composer config repositories.mageforge vcs https://github.com/OpenForgeProject/mageforge.git

# require module
composer require openforgeproject/mageforge:dev-main --prefer-source

# enable module
bin/magento setup:upgrade
```