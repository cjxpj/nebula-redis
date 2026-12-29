# redis_expire

面板事件：设置或取消键过期。参数 `{key, seconds?}`，`seconds` 为空 / `0` / `-1` 时取消过期；返回 `{status:"ok"}`。