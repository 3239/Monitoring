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
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
<img width="1845" height="962" alt="image" src="https://github.com/user-attachments/assets/51758bb5-5dc7-47b2-98b3-8afb17715278" />

 - Количество свободной оперативной памяти
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
<img width="1844" height="834" alt="image" src="https://github.com/user-attachments/assets/8055d2bb-8ae2-42fe-ae26-4dd854af7f95" />

 - Количество места на файловой системе
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
<img width="1857" height="832" alt="image" src="https://github.com/user-attachments/assets/d49a4f88-7cae-4230-916e-b762390526d4" />

### Dashboard

<img width="1841" height="791" alt="image" src="https://github.com/user-attachments/assets/809c630e-eedc-4887-9f7a-62770da5a4b3" />

## Задание 3

## Задание 4
