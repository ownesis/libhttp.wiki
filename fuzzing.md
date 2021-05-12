# Fuzzing test

- [HTTP-Header-Fuzzer](#HTTP-Header-Fuzzer)
- [HTTPFuzzer](#HTTPFuzzer)

## HTTP-Header-fuzzer
I create a simple TCP server with fork, HTTP-Header-Fuzzer raise error time-out, but i think the problem come from my TCP server and not LibHTTP.

### Github URL
 - [HTTP-Header-Fuzzer](https://github.com/laconicwolf/HTTP-Header-Fuzzer)

```shell
python3 http_header_fuzzer.py -v -uf url.txt -rt -lt -et -ct -uah -csv report.csv
```

### Options used
- `-rt` Test if header values appear in HTTP response.
- `-lt` Test how the length of a header value affects the HTTP response.
- `-et` Test how the application handles special characters as header values.
- `-ct` Test how the application handles commands as header values.
- `-uah` Fuzz the user agent header.

### Report
- [x] Reflection.
- [x] Length test.
- [x] Special char.
- [x] Command injection.
- [x] Random User-Agent.

# HTTPFuzzer 
I am creating a simple HTTP server, the same that I used for [HTTP-Header-Fuzzer](#HTTP-Header-Fuzzer).

I see on this [screenshot](https://github.com/mhaskar/HTTPFuzzer/blob/master/fuzz1.png) that the message `host down, check your debugger` may happened, so I used the same options as in the [README](https://github.com/mhaskar/HTTPFuzzer/blob/master/README.md) and HTTPFuzzer never returned this message to me, and nothing else in particular happened. 

### Github URL
- [HTTPFuzzer](https://github.com/mhaskar/HTTPFuzzer)

```shell
python2 HTTPFuzzer.py 192.168.1.6 4444 all 3000
```

### Options used
 - `3000` Path maximum bytes. 

`all` is:
 - Perform fuzzing on http methods [GET, POST, PUT, HEAD].
 - Perform fuzzing on HOST header.
 - Perform fuzzing on user agent header.

### Report
- [x] Methods fuzzing.
- [x] Host header.
- [x] User-Agent header.

