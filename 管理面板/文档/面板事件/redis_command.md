# redis_command

面板事件：执行任意 Redis 命令。参数 `{command, args:[...]}`；返回 `{status:"ok", resultText}`，命令错误返回 `{status:"error", error}`。