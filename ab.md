```
a1@MacBookPro2021 nginx % ab -c 1 -n 10 http://localhost/
This is ApacheBench, Version 2.3 <$Revision: 1901567 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient).....done


Server Software:        nginx/1.24.0
Server Hostname:        localhost
Server Port:            80

Document Path:          /
Document Length:        30201 bytes

Concurrency Level:      1
Time taken for tests:   7.475 seconds
Complete requests:      10
Failed requests:        0
Total transferred:      305640 bytes
HTML transferred:       302010 bytes
Requests per second:    1.34 [#/sec] (mean)
Time per request:       747.451 [ms] (mean)
Time per request:       747.451 [ms] (mean, across all concurrent requests)
Transfer rate:          39.93 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    1   2.0      0       6
Processing:   724  747  15.5    750     766
Waiting:      723  745  15.5    749     765
Total:        724  747  15.8    757     767

Percentage of the requests served within a certain time (ms)
  50%    757
  66%    758
  75%    761
  80%    766
  90%    767
  95%    767
  98%    767
  99%    767
 100%    767 (longest request)
```