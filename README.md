# Домашнее задание к занятию 4 «Работа с roles»
## Ansible Playbook: ClickHouse + Vector + Lighthouse

Переработанный плейбук из [Задания 3](https://github.com/armskm/ansible-task03) на использование ролей.

Репо с ролями:
1. [Vector](https://github.com/armskm/vector-role)
2. [Lighthouse](https://github.com/armskm/Lighthouse-role)

## Описание

Данный playbook автоматизирует установку и настройку трёх компонентов для сбора, хранения и визуализации логов на Debian 12:

- **ClickHouse** – колоночная СУБД для хранения больших объёмов данных.
- **Vector** – высокопроизводительный сборщик и маршрутизатор логов.
- **Lighthouse** – лёгкий веб-интерфейс для просмотра данных в ClickHouse.

Playbook предназначен для использования на трёх отдельных хостах (по одному на каждый компонент).

## Требования

- Ansible >= 2.12
- Целевые хосты с ОС Debian 12
- Доступ по SSH с использованием ключа (пользователь `debian`)
- Наличие файла инвентаря с группами `clickhouse`, `vector`, `lighthouse`

## Переменные

Переменные задаются в файле `vars.yml`:

| Имя | Описание |
| --- | -------- | 
| `clickhouse_version` | Версия ClickHouse |
| `clickhouse_packages` | Список пакетов ClickHouse |
| `vector_version` | Версия Vector |
| `vector_config_path` | Путь конфига Vector |
| `clickhouse_host` | Адрес сервера ClickHouse |
| `lighthouse_version` | Ветка репозитория Lighthouse |
| `lighthouse_install_dir` | Путь установки Lighthouse |
| `nginx_user` | Пользователь Nginx |

## Использование

Перед запуском плейбука необходимо установить роли:

```bash
ansible-galaxy install -r requirements.yml -p roles
```
