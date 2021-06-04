Welcome to the PySource wiki!
# THE CLI 
run it! there's documentation on how to use the program within the program :+1: 

# SYSTEM FUNCTIONS
this is specifically for using the included main.py in your own projects 

the main class, its name is Monitor but i recommend you import it like so`from main import Monitor` and use it like this `mon = Monitor(False)` setting the flag to false puts the Monitor class's functions into the system usable mode, True is for the CLI or if you want the functions to output human readable results itself thats just as possible

CPU - it has 1 bool option, weather or not to return the CPU usage as a total of all cores or the useage per core, True for Total False for per core. results are out of 100

MEM - it has 1 option which can take either mb or gb to print the results in mega bytes or gigabytes respectively (with system use mode on it will also make note of which mode it is in, useful for live switching between the two options)

DISK - same as above but for the ROOT SYSTEM DISK on unix systems this `/` on windows this is what ever disk the program was run from.

PROCESSES - This will return a list of every current process on the system **YES EVERY ONE IT CAN FIND** as such its a VERY long list on systems without alot of stuff going on so take note of that, it will just contain the process ID and the process NAME. 