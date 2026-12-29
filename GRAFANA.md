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
node_memory_MemAvailable_bytes IS BELOW 524288000
```
<img width="1837" height="913" alt="image" src="https://github.com/user-attachments/assets/4ff0efc5-043f-4bd6-912e-142570b40832" />

 Critical: Количество места на файловой системе
```
node_filesystem_avail_bytes{mountpoint="/"} IS BELOW 1073741824
```
<img width="1854" height="964" alt="image" src="https://github.com/user-attachments/assets/ebb43e16-d199-45c5-98fd-8c36197393b5" />

### Dashboard

<img width="1849" height="703" alt="image" src="https://github.com/user-attachments/assets/d958dcb8-ec7d-4a7d-b3c7-dc71bf48d50b" />

### Alerting

<img width="1054" height="790" alt="image" src="https://github.com/user-attachments/assets/ad9c47de-1eda-45cf-9a64-ea8c0628f02d" />

## Задание 4: Ссылка на JSON Model my Dashboard

https://github.com/3239/Monitoring/blob/e22ef7919556399c4a598247c39e4f562158bb48/dashboard.json
