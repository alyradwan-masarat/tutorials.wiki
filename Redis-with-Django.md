# First you need to install redis server 
## Steps :
1. `wget http://download.redis.io/releases/redis-5.0.7.tar.gz` .
2. `tar xzf redis-5.0.7.tar.gz`
3. `cd redis-5.0.7`
4. `make`
5. run redis `src/redis-server`
6. test server by `src/redis-cli` then type `set foo bar` , and get your value by ` get foo `

***

# Second you need to install redis client 
## Steps :
1. `pip install redis`
2. `from redis import Redis`
3. `r = Redis(host='127.0.0.1', port=6379, db=1)`

***

* **add location:** ` r.geoadd("cars",30.013768,31.753075,"my-car")` and `    r.geoadd("cars",30.090343,31.34852,"robins-car")`
* **get distance between two locations:** `res=r.geodist("cars","my-car", "robins-car","m")`
* **Documentation:** [redis client](https://redis-py.readthedocs.io/en/latest/_modules/redis/client.html) 