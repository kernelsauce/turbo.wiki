nonsence_httpserver_test.lua on a Lenovo Thinkpad W510 laptop running with LuaJIT on Ubuntu 11.10 gives this output from: 

> ab -n10000 -c1000 127.0.0.1:8888/


> Server Hostname:        127.0.0.1
> Server Port:            8888

> Document Path:          /
> Document Length:        16 bytes

> Concurrency Level:      1000
> Time taken for tests:   0.815 seconds
> Complete requests:      10000
> Failed requests:        0
> Write errors:           0
> Total transferred:      540000 bytes
> HTML transferred:       160000 bytes
> Requests per second:    12273.28 [#/sec] (mean)
> Time per request:       81.478 [ms] (mean)
> Time per request:       0.081 [ms] (mean, across all concurrent requests)
> Transfer rate:          647.22 [Kbytes/sec] received

> Connection Times (ms)
>               min  mean[+/-sd] median   max
> Connect:        0    2   4.3      0      19
> Processing:     8   13  10.0     10     227
> Waiting:        8   13  10.1     10     227
> Total:          9   15  12.8     11     227

> Percentage of the requests served within a certain time (ms)
>   50%     11
>   66%     11
>   75%     11
>   80%     12
>   90%     32
>   95%     51
>   98%     61
>   99%     63
>  100%    227 (longest request)
