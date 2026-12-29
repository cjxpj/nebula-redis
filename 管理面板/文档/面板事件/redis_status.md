# redis_status

面板事件：读取当前 Redis 连接状态，返回 `{connected, ping, address, database}`；未连接时 `connected` 为 `false`。