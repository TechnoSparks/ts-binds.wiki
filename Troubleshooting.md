ts-binds is tested quite rigorously by me. However due to different configurations and usage scenarios, it is possible that an issue might occur while using ts-binds and is out of my expectations

## Log file
ts-binds generates and writes to a log file located in your internal storage when ts-binds is executing something. You can locate the file and inspect it to see what is going on. The file name is `ts-binds.log`

## OBB folders are not binding and log doesn't say anything wrong or suspicious
OBB's real path is not `/data/media/0/Android/obb` but instead `/data/media/obb`. From here you can add a line couple similar as of this:  
```
folderbind rektOps /data/media/obb/com.rektops $sd/Android/obb/com.rektOps
# or even this if you're advanced:
folderbind aGame $int/../obb/net.agame $sd/Android/obb/net.agame
```

It is unclear why one must use the path of `/data/media/obb` although `mount -o bind` permits binding shared mount spaces.

## Can I merge folders instead of mirroring them?
No. ts-binds work by using a simple option from an available binary on your OS. “binding” a folder mirrors the contents, not merge them. Although ts-binds runs on Magisk, it doesn't necessarily means it can do what Magisk does (Magic Mount).

## Something doesn't work
Please create an issue and give as many information as possible on the matter. Information-deprived issues will not be entertained.

## tsbinds doesn't work at all, this is my first install
I would advice trying to run the `/magisk/ts-binds/service.sh` file in a terminal and see if there are any syntax errors. To do so, just type `/magisk/ts-binds/service.sh` in an elevated terminal and run.

If there are, then it is concluded that your device has both no bash binary and bash-syntax support for the `sh` environment. This means you cannot use ts-binds (in line with the requirements in `readme.md`), sorry.

If you insist, you may change some syntaxes in the shell files from bash to standard shell by yourself, and ts-binds may work.
