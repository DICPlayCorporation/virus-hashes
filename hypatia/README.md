# Базы Hypatia — резервная копия

Копии сигнатурных баз [Hypatia](https://github.com/MaintainTeam/Hypatia) от MaintainTeam,
которые использует DIC.Антивирус, Р-Антивирус и Рубин.Антивирус.

Каждая база лежит вместе с GPG-подписью (`.sig`); ключ подписи — `gpg.key` (`sign_key.txt`).
Перед использованием подпись нужно проверить — так же, как это делает приложение.

| Файл | Что внутри |
|---|---|
| `hypatia-md5-bloom.bin` | MD5 известных вредоносов (фильтр Блума) |
| `hypatia-sha1-bloom.bin` | SHA-1 |
| `hypatia-sha256-bloom.bin` | SHA-256 |
| `hypatia-domains-bloom.bin` | фишинговые и вредоносные домены |

Источник: https://maintainteam.github.io/HypatiaDatabases/ — дата снимка в имени папки.
