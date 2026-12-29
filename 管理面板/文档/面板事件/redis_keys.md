# redis_keys

面板事件：按匹配模式扫描键（SCAN）。参数 `{pattern?}`（默认 `*`）；返回 `{status:"ok", keys, total, truncated, pattern}`，最多返回前 500 个键。