# Лабораторная работа № 5 — Ansible Advanced

## Цель работы

Закрепить навыки автоматизации администрирования с помощью Ansible: установить Nmap на управляемых узлах, передать список целей в задачи плейбука, выполнить сканирование TCP-порта 80, сохранить стандартный вывод команд и вывести результаты.

## Исходная конфигурация

Работа выполняется на основе инфраструктуры Ansible, подготовленной ранее. Управляющий узел запускает плейбук для двух управляемых машин:

| Имя узла | IP-адрес | Назначение |
|---|---:|---|
| `mishgun2` | `10.0.2.16` | Управляемый узел |
| `mishgun3` | `10.0.2.17` | Управляемый узел |

Для подключения используется пользователь `runner`, повышение привилегий выполняется через `sudo`.

## Структура репозитория

```text
ansible-advanced-lab5/
├── README.md
├── inventory.ini
├── playbook.yml
├── targets.txt
├── report.docx
└── screenshots/
    ├── 01_inventory.png
    ├── 02_playbook_tasks.png
    ├── 03_playbook_header_and_tasks.png
    ├── 04_targets.png
    ├── 05_playbook_execution_start.png
    ├── 06_nmap_results.png
    ├── 07_nmap_results_second_target.png
    └── 08_play_recap.png
```

## Ход выполнения работы

### 1. Подготовка inventory.ini

В файле `inventory.ini` объявлена группа `webservers`, в которую входят два управляемых узла. Для группы заданы пользователь `runner` и параметры повышения привилегий.

```ini
[webservers]
mishgun2 ansible_host=10.0.2.16
mishgun3 ansible_host=10.0.2.17

[webservers:vars]
ansible_user=runner
ansible_become=true
ansible_become_method=sudo
```

Снимок конфигурации: ![Конфигурация inventory.ini](screenshots/01_inventory.png).

### 2. Подготовка списка целей

В `targets.txt` находятся адреса узлов, которые используются как цели сканирования. Каждый адрес записан с новой строки.

```text
10.0.2.16
10.0.2.17
```

Снимок файла: ![Список целевых IP-адресов в targets.txt](screenshots/04_targets.png).

### 3. Создание Ansible Playbook

Плейбук `playbook.yml` выполняется на группе `webservers`. Для задач используется пользователь `runner`; параметр `become: true` разрешает выполнять операции, требующие прав администратора.

```yaml
---
- name: Ansible Advanced - NMAP
  hosts: webservers
  remote_user: runner
  become: true
  become_method: sudo
  gather_facts: false

  tasks:
    - name: Install NMAP
      ansible.builtin.apt:
        name: nmap
        state: present
        update_cache: true

    - name: Show targets
      ansible.builtin.debug:
        msg: "{{ item }}"
      loop: "{{ lookup('file', './targets.txt').splitlines() }}"

    - name: Run NMAP
      ansible.builtin.shell: "nmap {{ item }} -p 80 -oG -"
      loop: "{{ lookup('file', './targets.txt').splitlines() }}"
      register: scan_results

    - name: Nmap output
      ansible.builtin.debug:
        msg: "{{ item.stdout_lines }}"
      loop: "{{ scan_results.results }}"
```

В плейбуке реализованы следующие действия:

1. **Install NMAP** — устанавливает пакет `nmap` на управляемых узлах с помощью модуля `apt`.
2. **Show targets** — считывает локальный файл `targets.txt` на управляющем узле с помощью `lookup('file', ...)`, разделяет содержимое на строки и выводит каждый адрес.
3. **Run NMAP** — запускает сканирование каждого адреса по TCP-порту 80. Параметр `-oG -` задаёт greppable-формат и направляет результат в стандартный вывод.
4. **Nmap output** — перебирает результаты, сохранённые переменной `scan_results`, и выводит строки `stdout_lines`.

Используется вариант, при котором файл целей читается локально на управляющем узле, а адреса передаются в задачи циклом `loop`.

Снимки плейбука: ![Задачи Ansible Playbook](screenshots/02_playbook_tasks.png) и ![Заголовок и задачи Ansible Playbook](screenshots/03_playbook_header_and_tasks.png).

### 4. Запуск плейбука

Плейбук запускается из каталога проекта следующей командой:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Во время выполнения Ansible последовательно устанавливает Nmap, выводит список целей, запускает сканирование с каждого управляемого узла и отображает собранные результаты.

Снимок выполнения: ![Запуск Ansible Playbook](screenshots/05_playbook_execution_start.png).

### 5. Анализ результатов сканирования

По представленному выводу Nmap оба узла доступны для сканирования. Для адресов `10.0.2.16` и `10.0.2.17` в результатах отображается TCP-порт `80/open` с протоколом HTTP.

Сканирование выполняется с двух управляемых узлов по двум адресам из файла `targets.txt`. Поэтому в сумме выполняются четыре проверки: каждая управляемая машина проверяет оба адреса.

Фрагменты вывода Nmap приведены на снимках:
- ![Результаты сканирования Nmap](screenshots/06_nmap_results.png);
- ![Результаты сканирования второго целевого узла](screenshots/07_nmap_results_second_target.png).

### 6. Итог выполнения

В итоговой сводке Ansible (`PLAY RECAP`) для обоих узлов указано:

| Узел | ok | changed | unreachable | failed |
|---|---:|---:|---:|---:|
| `mishgun2` | 4 | 2 | 0 | 0 |
| `mishgun3` | 4 | 1 | 0 | 0 |

Нулевые значения `unreachable` и `failed` подтверждают, что плейбук завершился без ошибок и оба управляемых узла успешно обработали задачи.

Снимок итоговой сводки: ![Итоговая сводка PLAY RECAP](screenshots/08_play_recap.png).

## Вывод

В ходе лабораторной работы был создан и выполнен Ansible Playbook для автоматизированной установки Nmap и сканирования заданных узлов. Список целей считывался с управляющего узла из файла `targets.txt` с помощью `lookup` и передавался задачам через цикл `loop`. Результаты выполнения команд сохранялись с помощью `register` в переменную `scan_results` и выводились через `debug`.

В результате сканирование было выполнено с обоих управляемых узлов по двум целевым IP-адресам. В выводе Nmap для TCP-порта 80 зафиксировано состояние `open`. Итоговый `PLAY RECAP` показал `failed=0` и `unreachable=0` для обоих узлов. Цель лабораторной работы достигнута.

## Использованные материалы

- Учебная презентация «Ansible Advanced», разделы о подготовке списка целей, установке Nmap, чтении файла целей через `lookup`, запуске сканирования и выводе результатов (слайды 42–49).
