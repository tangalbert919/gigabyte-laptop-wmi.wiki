## How to install
```
make
sudo insmod gigabyte-laptop.ko
```

If you have Secure Boot enabled, you must sign the compiled kernel module. See [this page from Ubuntu](https://ubuntu.com/blog/how-to-sign-things-for-secure-boot) on how to do that.

## How to remove
```
sudo rmmod gigabyte_laptop
```

