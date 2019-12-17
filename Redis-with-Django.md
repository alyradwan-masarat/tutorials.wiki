# First your need to install redis server 
## Steps :
1. `wget http://download.redis.io/releases/redis-5.0.7.tar.gz` .
2. `tar xzf redis-5.0.7.tar.gz`
3. `cd redis-5.0.7`
4. `make`
5. run redis `src/redis-server`
6. test server by `src/redis-cli` then type `set foo bar` , and get your value by ` get foo `