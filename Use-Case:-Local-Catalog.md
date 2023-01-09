We should be able to easily implement a local data catalog.
The catalog should produce/maintain DCAT-AP file.
Operations should be carried out using command line interface.

## Proposal for Implementation
This section describe how the use-case can be implemented using data-bot.

This use-case assume that user have publicly available data and want to create a data catalog.
The first step is to initialize data-bot instance:
```
data-bot init
```

Next user can create dataset using interactive form:
```
data-bot catalog dataset create
```

In the last step user can, again in interactive mode add distribution:
```
data-bot catalog distribution create
```

Finally user can publish the DCAT-AP file.
```
data-bot catalog export -f catalog.ttl
```





