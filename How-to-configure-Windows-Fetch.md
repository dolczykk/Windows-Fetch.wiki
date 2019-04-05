# Begin
Hi guys on this tutorial, I show you how to configure Windows Fetch let's go!
# First Step
Please open config.ini file with notepad or another text editor and you see this code.

![Code Output](https://github.com/MRmlik12/Windows-Fetch/blob/master/img/wiki5.PNG)

### Explaining lines
* `[WindowsFetch]` - Windows Fetch configuration data
* `default=false or true` - set the default settings or not
* `picture=big, small or null` - set the Windows Fetch Image Size
* `remove_domain=false or true` - removes domain 
* `[WindowsFetch_Remove]` - removes informations lines
* `1=0, 2=1...` - remove one line 1 is true, 0 is false
![](https://github.com/MRmlik12/Windows-Fetch/blob/master/img/wiki1.jpg)

# Second Step
Let's assume that if you want remove `clr version` line. First change `default` value to `false` and `WindowsFetch_Remove`
`5` value to 1 and save file. Second run Windows Fetch and hurray it's works!
* Default Value
![](https://github.com/MRmlik12/Windows-Fetch/blob/master/img/wiki2.JPG)
* Second Value
![](https://github.com/MRmlik12/Windows-Fetch/blob/master/img/wiki3.JPG)
* Results
![](https://github.com/MRmlik12/Windows-Fetch/blob/master/img/wiki4.jpg)

  
