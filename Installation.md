### Installation 
Installing orac/sidekick/pure data for the first time:
a) network connection
ensure your tt is connected to your local network via wifi, and that it has connection to the internet.

b) log in to tt
```
ssh we@norns.local (password: sleep) 
```
c) run the installer
copy n' paste the following command to your tt, and press enter
```
sudo curl https://thetechnobear.github.io/apt-norns/install.sh | sh
```

Thats it your done, subsequent updates can be done directly from Sidekick (see below).


note: if you installed orac/sidekick using the old method of copying files to the tt, you should use this 'first time install' procedure too.

### Updates to Orac/Sidekick 
when you would like to update Orac and Sidekick, you can do this directly from Sidekick
simple:

- network connection
ensure your tt is connected to your local network via wifi, and that it has connection to the internet.
- in Sidekick, select 'Check for updates' from the menu 
this will then automatically update whatever components are needed to be updated.

note: updating will currently delete the ~/sidekick folder, so please backup your patches before doing an update.
(this is a 'known issue')

