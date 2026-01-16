# Ansible Infrastructure Lab (Docker + Nginx + Postgres + Yandex Cloud)

## 📌 Описание проекта

Данный проект — учебная, но приближённая к production лабораторная работа по Ansible.  
Цель — автоматизировать настройку серверов в Yandex Cloud с использованием Ansible, Docker и role-based архитектуры.

В рамках проекта:
- используется **Ansible roles**
- разделение конфигураций по **inventory (prod/stage-ready)**
- применяется **Ansible Vault** для хранения секретов
- инфраструктура разворачивается по **SSH**
- сервисы запускаются в **Docker-контейнерах**

Проект является финальной практикой по Ansible перед переходом к изучению Terraform.


## 🧱 Архитектура

### Инфраструктура

| Хост | Роль |
|-----|-----|
| nginx1 | Nginx (Docker) |
| nginx2 | Nginx (Docker) |
| postgres1 | PostgreSQL (Docker) |

Все серверы:
- работают в Yandex Cloud
- управляются по SSH
- получают конфигурацию через Ansible


## 🗂 Структура проекта

```
├── inventories/
│ └── prod/
│ ├── hosts.yml
│ ├── group_vars/
│ │ ├── all.yml
│ │ └── postgres/
│ │ ├── main.yml
│ │ └── vault.yml
│ └── host_vars/
│ ├── nginx1.yml
│ └── nginx2.yml
│
├── playbooks/
│ └── site.yml
│
├── roles/
│ ├── docker/
│ │ └── tasks/main.yml
│ │
│ ├── nginx/
│ │ ├── defaults/main.yml
│ │ ├── tasks/main.yml
│ │ ├── handlers/main.yml
│ │ └── templates/nginx.conf.j2
│ │
│ └── postgres/
│ ├── defaults/main.yml
│ └── tasks/main.yml
│
├── ansible.cfg
└── README.md
```

## ⚙️ Используемые технологии

- **Ansible**
- **Docker**
- **Docker containers**
- **Ansible Vault**
- **Yandex Cloud**
- **Nginx**
- **PostgreSQL**
- **SSH**

## 🔐 Работа с секретами

Для хранения чувствительных данных используется **Ansible Vault**.

```
inventories/prod/group_vars/postgres/vault.yml
```

## 🧠 Принципы, используемые в проекте

- Role-based архитектура
- Inventory-scoped variables
- Separation of concerns
- Idempotency
- Docker-first подход
- Secrets are mandatory (assert checks)
- One role — multiple environments
- 
## 🚀 Запуск проекта

## Нулевой шаг лабы - создание машинок

<img width="689" height="226" alt="image" src="https://github.com/user-attachments/assets/1b367f83-26b5-4b83-b6aa-8fc5a2c97316" />

При создании вмок создадим SSH ключи для подключения к каждой вмк, чтобы наш ansible мог к ним коннектиться

### 1️⃣ Установить зависимости

На управляющей машине:

```
sudo apt update
sudo apt install ansible -y
```

### 2️⃣ Проверить доступ по SSH

`ansible -i inventories/prod/hosts.yml all -m ping`

<img width="639" height="168" alt="image" src="https://github.com/user-attachments/assets/55a3ff97-d927-449c-8ba4-437580087111" />
<img width="702" height="82" alt="image" src="https://github.com/user-attachments/assets/4957e831-08bd-40ff-96cc-2ef18ef6fe26" />

### 3️⃣ Запуск playbook

`ansible-playbook -i inventories/prod/hosts.yml playbooks/site.yml  --vault-id prod@prod_vaull_pass.txt`

<img width="694" height="231" alt="image" src="https://github.com/user-attachments/assets/de97b7c9-769a-49e8-a075-75ff70a880c5" />


## 🔁 Перезапуск контейнеров

Для применения конфигураций используется **recreate**, а не restart:

`recreate: yes`

Это соответствует Docker best practices.


## 🧪 Проверка

После успешного деплоя:

`curl http://<nginx1_ip> curl http://<nginx2_ip>`

Оба сервера возвращают разные сообщения, заданные через `host_vars`.

<img width="683" height="162" alt="image" src="https://github.com/user-attachments/assets/377d53c6-fbe1-4b71-9bb7-bf5ceda174f3" />

<img width="673" height="126" alt="image" src="https://github.com/user-attachments/assets/03d9a15a-e324-4ffa-8eda-5ab985a3bd95" />

### Заодно проверим подключение к нашей третьем машинке с PostgreSQL

<img width="506" height="152" alt="image" src="https://github.com/user-attachments/assets/3b4820da-36d3-4e20-9c27-afe7beb4e3fb" />

Как видим, все успешно запустилось и работает как часы

## 📌 Что было изучено

```
Ansible inventory и variable precedence

Работа с group_vars и host_vars

Role defaults и overrides

Docker containers через Ansible

Ansible Vault и vault-id

Idempotent handlers

Ошибки Docker vs systemd (recreate vs restart)

Production-style структура проекта
```

### Автор: Илюха Рябинин - Junior DevOps 
