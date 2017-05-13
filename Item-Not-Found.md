**Notice**   
This is applicable to primarily Windows users (*7*,*Vista*,*8*,*10*). This may or may not apply to OS X or Linux users.  

# Issue  
The user attempts to delete a directory, or folder, that results in a pop-up window with the title **Item not found!**  
A description that will mention something about how the folder no longer exists and gives you the option *Try again* which will lead you back to that same window. The cause might be due to an improper unzipping of the folder, such as being cancelled midway. 

# Solution
Pull up a terminal like *Cmder* and follow these instructions:  
* Change to the directory with a d-tag   
```
cd /d [Your directory]   
```

* Check the contents of your directory  
```
dir /x   
```

* There are five columns followed by a log of the current memory space of the directory  
| Date | Time | Type | Hash | Name |  
| ---- | ---- | ---- | ---- | ---- |  
| 11/29/2017 | 4:20 AM | <DIR> | EXAMPLE~1 | Example of deleting folders |   

* Proceed to remove that directory with some tags and the hash index
```
rmdir /q /s EXAMPLE~1
```