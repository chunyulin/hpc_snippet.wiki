On TWCC container, the default python path can be checked via:
```
$ pip show numpy
...
Name: numpy
Version: 1.17.3
Location: /usr/local/lib/python3.6/dist-packages
...
```


# The default python pip installation path can be configurate in `~/.pip/pip.conf`:
[global]
cache-dir = /tmp
target = /usr/local/lib/python3.6/site-packages

[install]
user = false

# Also remember to include the path in the PYTHONPATH via:
```
export PYTHONPATH=/usr/local/lib/python3.6/site-packages:${PYTHONPATH}
```

# Then, just `sudo pip ...`. And you can checkpointing the settting in a container or others.
