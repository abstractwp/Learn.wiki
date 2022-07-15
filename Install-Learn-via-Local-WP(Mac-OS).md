If you don't want to install WP Learn via docker, you can use LocalWP as alternative option(LocalWP already have composer and wp cli).

## There are steps to do it.

### Pull Learn git repository.
On terminal go to your LocalWP sites folder(Default of LocalWP is ~/Local Sites)

```
git clone git@github.com:abstractwp/Learn.git learn # Clone to learn folder (~/Local Sites/learn).
cd learn
git checkout trunk
yarn && composer install && yarn workspaces run build
```

**If yarn not install dependencies of node for plugin & theme we must manually to install as below**

```
cd ~/Local Sites/learn/wp-content/plugins/wporg-learn
npm install
cd ~/Local Sites/learn/wp-content/mu-plugins/pub/locale-switcher
npm install
cd ~/Local Sites/learn/wp-content/themes/pub/wporg-learn-2020
npm install
```
Then back to root folder `~/Local Sites/learn/` and run `yarn workspaces run build` again.



### Create LocalWP site.
On LocalWP, create new site (e.g wplearn). Once the site created, click on **Open site shell** 

```
rm -rf wp-content # remove default wp-content folder
ln -s ~/Local Sites/learn/wp-content wp-content # Create symlink for wp-content folder
ln -s ~/Local Sites/learn/.wp-env .wp-env # Create symlink for database import later.
```

### Setup site
Download https://gist.github.com/danhthong/ae4bfef820b693a09354c60d08c86da2 to public folder (wp-learn-local.sh)
run `./wp-learn-local.sh`. 

Right now we can continue on `learn` repository and check the site by LocalWP.
