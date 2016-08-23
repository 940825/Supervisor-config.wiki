# Supervisor介绍

Supervisor是由Python开发的 client/server 系统, 可以管理和监控类UNIX操作系统上的进程, 它可以同时启动, 关闭多个进程,使用起来非常方便,简单来说, Supervisor就是一款linux进程管理工具

## 组成部分
Supervisor 主要由2部分组成
### 1. supervisord(server 部分): 主要负责管理子进程, 响应客户端命令以及日志的输出等;
### 2. supervisorctl(client 部分): 命令行客户端, 用户可以通过它与不同的supervisord 进程联系, 获取子进程的状态等

## 安装
可以直接用pip安装:
```bash
sudo pip install supervisor
```
如果是Ubuntu系统, 也可以用 ```apt-get ```

安装完成边可以使用supervisor管理进程了
