Welcome to the swarmnotes wiki!


## getting sudo in the machine created by docker-machine

```
docker-machine ssh <machine>

sudo -i
```

# clearing vbox interfaces

```
sudo ifconfig vboxnet0 down && sudo ifconfig vboxnet0 up
``