CookiePE is configurable.  
You can configure appearance, preferences and much other things.
# Configurations are dangerous!
It may be usefull but it also can broke your PE, Computer, Hardware!  
So we recommend you to configure **nothing**!
***
Configurations are stored in files like `.cfg`, `.reg`, `.ini` or `.peconf`.
# Working with them
We can change their content using cookieshell by running
```batchFile
cookieshell.exe
configuration-change -f <directory\file>
```
So there is an example:
```
cookieshell.exe
configuration-change -f peconfig\\appearance0\appearance.cfg
rem that file does not exist btw :)
```
## Applying changes
Please, save unsaved work... This will restart your computer.
```
configuration-apply -all
```
# `.cfg` files