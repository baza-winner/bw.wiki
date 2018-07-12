Чтобы в браузере (Chrome, Firefox и т.п.) корректно работал `https` на `localhost`, Вам нужно [установить корневой сертификат](https://www.bounca.org/tutorials/install_root_certificate.html), который находится в `$_bwDir/ssl/rootCA.pem` (обычно в `~/.bw/ssl/rootCA.pem`)
Для этого достаточно выполнить команду
```
bw install rootCert
```

## Firefox на macOS
Для Firefox на macOS необходимо добавить корневой сертификат вручную, следуя [инструкции](https://wiki.wmtransfer.com/projects/webmoney/wiki/Installing_root_certificate_in_Mozilla_Firefox)


