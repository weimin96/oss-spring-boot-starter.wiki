所有的的配置说明

| 配置项             | 类型     | 默认值 | 说明                    |
|-----------------| -------- | ------ |-----------------------|
| oss.enable      | boolean  | false   | 是否启用 OSS              |
| oss.endpoint    | String   |        | 端点                    |
| oss.bucket-name | String   |        | bucket 名称             |
| oss.access-key  | String   |        | 访问密钥 ID               |
| oss.secret-key | String   |        | 访问密钥                  |
| oss.cross       | boolean  | false  | 是否允许跨域                |
| oss.type        | String   |        | OSS 类型（可选值：obs/minio） |
| oss.max-connections       | int   |    50    | 最大连接数 默认50 |
| oss.connection-timeout        | int   |   10000     | 连接超时 默认10s |
| oss.http.prefix | String   |        | 访问端点前缀                |
| oss.http.enable | boolean  | false  | 是否启用 Web 端点           |