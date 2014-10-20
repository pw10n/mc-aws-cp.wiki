Migrated
```
$ curl https://api.mojang.com/profiles/minecraft --data "[\"echo0101\"]" -H "Content-Type: application/json"
[{"id":"df59a9ca206a4107bea32a12251f8357","name":"echo0101"}]
```

Unmigrated
```
$ curl https://api.mojang.com/profiles/minecraft --data "[\"bujiie\"]" -H "Content-Type: application/json"
[{"id":"e630f555f8c64af78b3a8ab3f41e0ffe","name":"bujiie","legacy":true}]
```

Nonexistent
```
$ curl https://api.mojang.com/profiles/minecraft --data "[\"nonexistent10034\"]" -H "Content-Type: application/json"
[]
```


See [Mojang/AccountsClient - HttpProfileRepository.java](https://github.com/Mojang/AccountsClient/blob/master/src/main/java/com/mojang/api/profiles/HttpProfileRepository.java)