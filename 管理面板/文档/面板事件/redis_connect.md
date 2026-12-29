# redis_connect

面板事件：创建并保存 Redis 实时连接。参数 `{address, password?, database?}`；返回 `{status:"ok", connected, ping, address, database}`，连接失败返回 `{status:"error", error}`。