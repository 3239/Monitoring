# Домашнее задание к занятию 14 «Средство визуализации Grafana»

## Задание 1

<img width="1848" height="1048" alt="image" src="https://github.com/user-attachments/assets/24a0f1d6-a660-4957-9ace-1b900e8dcd49" />

<img width="1847" height="1046" alt="image" src="https://github.com/user-attachments/assets/131b7f03-fae3-430e-87f5-a5bcd1fe02f0" />

## Задание 2

### Утилизация CPU для nodeexporter (в процентах, 100-idle)
promql
```
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
### CPULA 1/5/15
### количество свободной оперативной памяти
### количество места на файловой системе

## Задание 3

## Задание 4
