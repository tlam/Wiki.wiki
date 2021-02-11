## View keys stored in memcached

Assuming you have memcached running in a docker container locally at port 11211, you can list the number of unique keys with

    $ echo -e "stats items" | nc localhost 11211
    STAT items:9:number 1
    STAT items:9:age 6
    STAT items:11:number 1
    STAT items:11:age 6
   
The identification immediately on the right of `items:` indicates a key. View the key name with

    $ echo -e "stats cachedump 11 100" | nc localhost 11211