ts-binds relies on a configuration file located on the internal storage of your device for any of its features to work. The filename is `ts-binds-folderlist.txt` and is editable by user with any text editors. We will call this file as `folderlist`.

## Syntax
This is the syntax that you must follow when adding a “folder couple”:  
```
folderbind <Bind/couple name> $sd<SD path> $int<Internal path>
```

All three arguments are **required** and the arguments **must** be quoted if there is a whitespace.

**Bind/couple name**  
This gives the “folder couple” a name so that you can easily do operations on it in terminal functions.

**SD path**  
This is the source path that you want the folder pair to mirror from. `$sd` is a variable that contains the absolute path to your sdcard folder in `/storage/xxxx-xxxx`.

**Internal path**  
This is the target path that you want to mirror to the source path. `$int` is a variable that contains the absolute path to your internal storage folder which is `/data/media/0`

## Adding a folder couple
### Common couple
When you open the `folderlist`, you can see a simple reference text block with one example concerning WhatsApp folder. That is basically how you bind two different paths.  
```
folderbind whatsapp "$sd/Application Data/WhatsApp" $int/WhatsApp
```  
This makes the WhatsApp folder in internal storage (`/WhatsApp`) to mirror with the contents of your own WhatsApp folder on your SD Card (`/Application Data/WhatsApp`)

**Note** that both folders must exist beforehand otherwise the bind operation will fail. Any errors and success will be recorded in a log file located in your internal storage.

That is basically it

### Uncommon couple
If you are intending to create a folder couple that doesn't involve between internal and external storages, the `$sd` and `$int` are optional variables and can be removed. For example, if you wish to bind your own created folder in `/data/myOwnFolder` to `/system/app/Something` you can add a folder couple similar to this  
```
folderbind overwriteSystem /data/myOwnFolder /system/app/Something
```

### File couple!
Although against the semantic meaning of a “folder couple”, you could also bind two different files together with the very same syntax.  
```
folderbind myhosts /data/myhosts.txt /system/etc/hosts
```  
Note that this will hide the destination file (in this example `/system/etc/hosts`) on your device. Reason for this is rather unknown.

Also if you are going to use this “systemless” hosts method, it is recommended to turn off the “systemless hosts support” in Magisk Manager Settings to avoid conflicts.

## Handling Media Storage Duplicates
By default, Android indexes media if the folder or file is not hidden, or if a directory do not contain a `.nomedia` file. If you bind two different folders of which have any properties mentioned, you will end up with a duplicating content if viewed via a Gallery.

There is no fix to this as of now, but you can workaround this issue by simply implementing the said properties. You may either hide the destination folder by appending a dot (.) in front of the folder's name, or simply add a `.nomedia` file and end up both directories unindexed.

## Apply changes
To apply your changes without rebooting, open a terminal emulator and run `su -c tsbinds reinit`. This basically re-run the shell script that is supposed to be run during boot-up.

Alternatively you can also use this longer shell one liner: `su -c tsbinds update; su -c tsbinds bind all`

Or you can just reboot.

## Troubleshooting
Please inspect the log file generated in your internal storage with the file name `ts-binds.log` to have an insight of what is going on when expected folder couple doesn't work.

You might also want to check the [Troubleshooting](https://github.com/TechnoSparks/ts-binds/wiki/Troubleshooting) page.
