## Кейс 1. Установка и запуск SSH-сервера

### Действия

1. Установлен пакет `openssh`

2. Запущен сервис `sshd`

3. Проверен статус работы сервиса и прослушиваемый порт

### Результат

Запуск SSH-сервер успешен, порт 22 открыт

### Скриншоты

<details>
<summary>Запуск SSH-сервера</summary>

![Запуск SSH-сервера](./assets/1.1_start_ssh.png)
</details>

<details>
<summary>Проверка IP-адреса</summary>

![Проверка IP-адреса](./assets/1.2_ip_addr.png)
</details>

<details>
<summary>Проверка порта 22</summary>

![Проверка порта 22](./assets/1.3_check_port.png)
</details>

---

## Кейс 2. Подключение к серверу по SSH

### Действия

1. Выполнено подключение

2. Отредактирован файл `/etc/ssh/sshd_config` для входа по паролю

3. Сервис перезапуще для применения изменений

### Результат

Успешное подключение с использованием пароля

### Скриншоты

<details>
<summary>Успешное подключение по SSH</summary>

![Успешное подключение](./assets/2.1_successful_connect.png)
</details>

<details>
<summary>Настройка sshd_config</summary>

![Настройка конфигурации](./assets/2.2_for_connection_with_passwd_we_needed_to_change_sshd_config.png)
</details>

---

## Кейс 3. Копирование файлов с помощью SCP

### Действия

1. Копирование с хоста на ВМ

2. Проверка наличия файла на виртуальной машине

3. Копирование с ВМ обратно на хост

4. Проверка файла на хосте

### Результат

Файлы успешно переданы в обе стороны

### Скриншоты

<details>
<summary>Копирование с хоста на ВМ</summary>

![Хост → ВМ](./assets/3.1.1_from_host_to_vm.png)
</details>

<details>
<summary>Проверка файла на ВМ</summary>

![Проверка на ВМ](./assets/3.1.2_check_on_vm.png)
</details>

<details>
<summary>Копирование с ВМ на хост</summary>

![ВМ → Хост](./assets/3.2.1_from_vm_to_host.png)
</details>

<details>
<summary>Проверка файла на хосте</summary>

![Проверка на хосте](./assets/3.2.2_check_on_host.png)
</details>

---

## Кейс 4. Работа с ключами SSH

### Действия

1. На хосте сгенерирована пара ключей

2. Публичный ключ добавлен на ВМ в файл `/root/.ssh/authorized_keys`

3. Настроен файл `sshd_config` для разрешения аутентификации по ключу

4. Выполнено подключение без пароля

### Результат

Аутентификация по ключам работает корректно

### Скриншоты

<details>
<summary>Генерация ключей</summary>

![Генерация ключей](./assets/4.1_generate_windows_client_key.png)
</details>

<details>
<summary>Установка публичного ключа на ВМ</summary>

![Установка ключа](./assets/4.2_install_public_key_on_wsl_vm.png)
</details>

<details>
<summary>Настройка sshd_config для входа по ключу</summary>

![Настройка конфигурации](./assets/4.3_configure_sshd_config_to_accept_key.png)
</details>

<details>
<summary>Успешное подключение без пароля</summary>

![Подключение без пароля](./assets/4.4_successfully_connect_from_windows_with_a_key.png)
</details>

---
