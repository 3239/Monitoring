# Домашнее задание к занятию 14 «Средство визуализации Grafana»

## Задание 1

<img width="1848" height="1048" alt="image" src="https://github.com/user-attachments/assets/24a0f1d6-a660-4957-9ace-1b900e8dcd49" />

<img width="1847" height="1046" alt="image" src="https://github.com/user-attachments/assets/131b7f03-fae3-430e-87f5-a5bcd1fe02f0" />

## Задание 2

 - Утилизация CPU для nodeexporter (в процентах, 100-idle)
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
<img width="1832" height="805" alt="image" src="https://github.com/user-attachments/assets/fbe4b15f-dcfd-481e-8cc8-4b1b0fc71c7f" />

 - CPULA 1/5/15
```
node_load1
```
```
node_load5
```
```
node_load15
```
<img width="1845" height="962" alt="image" src="https://github.com/user-attachments/assets/51758bb5-5dc7-47b2-98b3-8afb17715278" />

 - Количество свободной оперативной памяти
```
node_memory_MemAvailable_bytes
```
<img width="1844" height="834" alt="image" src="https://github.com/user-attachments/assets/8055d2bb-8ae2-42fe-ae26-4dd854af7f95" />

 - Количество места на файловой системе
```
node_filesystem_avail_bytes{mountpoint="/"}
```
<img width="1857" height="832" alt="image" src="https://github.com/user-attachments/assets/d49a4f88-7cae-4230-916e-b762390526d4" />

### Dashboard

<img width="1841" height="791" alt="image" src="https://github.com/user-attachments/assets/809c630e-eedc-4887-9f7a-62770da5a4b3" />

## Задание 3

 - Warning: Утилизация CPU для nodeexporter (в процентах, 100-idle)
```
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
```
<img width="1858" height="998" alt="image" src="https://github.com/user-attachments/assets/adfa5a86-a065-45ff-a569-5b70588be117" />

 - Warning: CPULA 1
```
node_load1 > 4
```
<img width="1844" height="913" alt="image" src="https://github.com/user-attachments/assets/c7e81208-9a14-49fb-914e-a197c7761d9c" />

 - Critical: Количество свободной оперативной памяти
```
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100 < 10
```
<img width="1844" height="834" alt="image" src="https://github.com/user-attachments/assets/8055d2bb-8ae2-42fe-ae26-4dd854af7f95" />

 Critical: Количество места на файловой системе
```
node_filesystem_avail_bytes{mountpoint="/", fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{mountpoint="/", fstype!~"tmps|overlay"} * 100 < 15
```
<img width="1857" height="832" alt="image" src="https://github.com/user-attachments/assets/d49a4f88-7cae-4230-916e-b762390526d4" />

### Dashboard

<img width="1841" height="791" alt="image" src="https://github.com/user-attachments/assets/809c630e-eedc-4887-9f7a-62770da5a4b3" />

## Задание 4
