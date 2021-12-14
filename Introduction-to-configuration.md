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
![](https://github.com/COOKIE-1816/CookiePE/blob/main/dv45.png)
## Comments
Comments are text which is ignored by compiler. In CookiePE config it can be only single line.  
They usually starts by `##`. Here is another example:
```
## To get help, execute X:\Windows\cpe\cPDq.exe ;)
```
## Variables
Variable is a "core" of .cfg files.
```
## They're like this
VARIABLE_NAME=VALUE

## Example:
ALPHABET=LEARN-IT-YOURSELF
```
If there are special characters (,.!@#$%^&*()/ spacebar tab), we cover value with `""`
```
EXAMPLE="Just Do It Like Here"
```