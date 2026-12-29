# redis_get

面板事件：读取指定键的类型、剩余过期秒数与值。参数 `{key}`；结果 `{status:"ok", key, type, ttl, valueText}`，字符串直接返回原文，哈希 / 列表 / 集合 / 有序集合返回 JSON 文本。