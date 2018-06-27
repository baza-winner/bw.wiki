# Подготовка к разворачиванию проекта

1. Установить [bw.bash](https://github.com/baza-winner/bw)

```
curl -o ~/bw.bash -L sob.ru/bw && . ~/bw.bash
```

2. Установить [git](https://git-scm.com/)

```
bw install git
```

3. Подготовить .ssh-ключи для доступа к [git@github.com:baza-winner](https://github.com/baza-winner)

```
bw install github-keygen
bw github-keygen Имя-Пользователя-на-github
```
После выполнения второй команды откроется страница https://github.com/settings/keys в браузере, публичная часть ключа при этом будет находится в буфере обмена. Надо нажать на зеленую кнопку `New SSH key` и в поле `Key` вставить из буфера публичную часть ключа, указав в поле `Title` название системы, в которой был сгенерен SSH-ключ.
Завершить процедуру нажатием на зеленую кнопку `Add SSH key`



