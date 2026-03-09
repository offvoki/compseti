# ЛР3 — Ansible + Caddy

## Цель работы

Изучить основы работы с системой автоматизации **Ansible**, освоить выполнение **ad‑hoc команд**, создание **playbook** и ролей, а также автоматическую установку и настройку веб‑сервера **Caddy**.

---

# 1. Подготовка окружения и установка Ansible

Сначала был установлен пакетный менеджер **pip** для Python.

```bash
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py && python3 get-pip.py
```

После этого был установлен **Ansible**:

```bash
python3 -m pip install ansible --break-system-packages
```

---

# 2. Настройка inventory и конфигурации Ansible

Был создан конфигурационный файл **ansible.cfg**.

### Содержимое файла

```ini
[defaults]
host_key_checking = false
inventory = inventory/hosts
```

Затем была создана структура **inventory**.

![Структура проекта](/lr3/2026-03-08%2006.03.36.jpg)

---

# 3. Проверка подключения и выполнение ad-hoc команд

Проверка подключения к локальному хосту:

```bash
ansible my_servers -m ping -c local
```

![Проверка подключения](/lr3/2026-03-08%2006.03.43.jpg)

### Создание файла через модуль shell

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > $HOME/test.txt'
```

### Проверка содержимого файла

```bash
cat ~/test.txt
```

### Удаление файла

```bash
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
```

![Создание и удаление файла](/lr3/2026-03-08%2006.03.51.jpg)

---

# 4. Создание роли и установка Caddy

Для автоматической установки веб‑сервера была создана роль.

![Структура роли](/lr3/2026-03-08%2006.03.55.jpg)

## Настройка tasks

```yaml
- name: Install prerequisites
  apt:
    pkg:
      - debian-keyring
      - debian-archive-keyring
      - apt-transport-https
      - curl

- name: Add key for Caddy repo
  apt_key:
    url: https://dl.cloudsmith.io/public/caddy/stable/gpg.key
    state: present
    keyring: /usr/share/keyrings/caddy-stable-archive-keyring.gpg

- name: add Caddy repo
  apt_repository:
    repo: "deb [signed-by=/usr/share/keyrings/caddy-stable-archive-keyring.gpg] https://dl.cloudsmith.io/public/caddy/stable/deb/debian any-version main"
    state: present
    filename: caddy-stable

- name: add Caddy src repo
  apt_repository:
    repo: "deb-src [signed-by=/usr/share/keyrings/caddy-stable-archive-keyring.gpg] https://dl.cloudsmith.io/public/caddy/stable/deb/debian any-version main"
    state: present
    filename: caddy-stable

- name: Install Caddy webserver
  apt:
    name: caddy
    update_cache: yes
    state: present
```

---

## Создание Playbook

```yaml
---
- name: Install and configure Caddy webserver
  hosts: my_servers
  connection: local
  become: true
  roles:
    - caddy_deploy
```

![Запуск playbook](/lr3/2026-03-08%2006.04.00.jpg)

После выполнения сервис **Caddy** был успешно запущен.

![Статус сервиса](/lr3/2026-03-08%2006.04.03.jpg)

---

# 5. Выполнение задания

## Переписывание ad-hoc команд в Playbook

Был создан файл **file_tasks.yml**.

```yaml
---
- name: File operations playbook
  hosts: my_servers
  connection: local

  tasks:
    - name: Create test file
      shell: echo test_file_content > $HOME/test.txt

    - name: Change file content
      shell: echo changed_content > $HOME/test.txt

    - name: Delete test file
      file:
        path: $HOME/test.txt
        state: absent
```

![Выполнение playbook](/lr3/2026-03-08%2006.04.07.jpg)

---

## Расширение конфигурации Caddy

В роли был добавлен шаг создания собственной страницы.

Файл:

```
roles/caddy_deploy/tasks/main.yml
```

Добавленные задачи:

```yaml
- name: Create custom index page
  copy:
    dest: /usr/share/caddy/index.html
    content: |
      <html>
      <head>
          <title>My Caddy Server</title>
      </head>
      <body>
          <h1>Hello World from Ansible!</h1>
          <p>LR3 - Caddy configured successfully.</p>
      </body>
      </html>

- name: Reload Caddy
  service:
    name: caddy
    state: reloaded
```

После повторного запуска playbook веб‑сервер начал отображать собственную страницу.

![Результат работы сервера](/lr3/2026-03-08%2006.04.14.jpg)

---

# Вывод

В ходе лабораторной работы была изучена система автоматизации **Ansible**. Были освоены основные команды, создание **inventory**, выполнение **ad‑hoc команд** и написание **playbook**. Также была создана роль для автоматической установки веб‑сервера **Caddy** и реализована настройка собственной веб‑страницы.