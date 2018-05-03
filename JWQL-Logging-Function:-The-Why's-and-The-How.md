# What is logging_functions.py and why should I use it?
[Logging_functions.py] is a module that will allow us automatically log the execution of any script it is implemented in.  

# How do I use it? 

At the top of your script you will need to import the various logging functions like thus: 
```
from logging.logging_functions import configure_logging
from logging.logging_functions import log_info
from logging.logging_functions import log_fail
```

Then, above the `main()' function of your script you need to add the log fail and log info decorators like such: 

```
@log_fail
@log_info 
this_is_my_module_main():
...
```

Lastly, you need to place some config and logging calls in the end portion:

```
if __name__ == '__main__':

    module = os.path.basename(__file__).strip('.py')
    configure_logging(module)
    logging.getLogger(module)

    this_is_my_module_main()
```
# Quick warning! Beware 'print' statements!
You will also need to double check that you change any `print()` statements from your function into `logging.info()` statements. This allows the logging_functions to run fully AND keeps track of that information in your log file, i.e. it will print that information to your log file. 

Example: 

Instead of this: 
```
print('Starting the function run: ')
...
print(file_list_the_function_made)
...
print('Finished with the list')
```

Have this information added in this way: 
```
logging.info('Starting the function run: ')
...
logging.info(file_list_the_function_made)
...
logging.info('Finished with the list')
```


# Where will I find my log files? 
The log files will be available in `/grp/jwst/ins/jwql/logs/<module>/<module_log_filename>`. 