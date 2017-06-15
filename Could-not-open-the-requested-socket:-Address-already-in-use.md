Android Studio で GAE に乗せるアプリを開発しているとき、ローカルで立ち上げようとすると以下のようなエラーが出た

```
Could not open the requested socket: Address already in use
Try overriding --address and/or --port.
```

Run → Edit Configurations... で使っている port 確認

```bash
$ lsof -i:8080
COMMAND   PID    USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
java    74792  sojiro   48u  IPv6 0xXXXXXXXXXXXXXXXX      0t0  TCP *:http-alt (LISTEN)
```

```bash
$ kill -9 74792
```