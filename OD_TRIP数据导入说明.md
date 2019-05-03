### 1. 修改Datax postgresqlwriter配置
${DATAX_HOME}/plugin/writer/postgresqlwriter/plugin.json

把“com.alibaba.datax.plugin.writer.postgresqlwriter.PostgresqlWriter”改成“com.alibaba.datax.plugin.writer.postgresqlwriter.PostgresqlWriterWithHolder”

### 2.建PostgreSQL数据表
[建表脚本](https://github.com/mouse3150/mouse3150.github.io/wiki/OD_TRIP%E5%BB%BA%E8%A1%A8SQL)

### 3.组织数据
将数据整理成[OD_TRIP数据规格](https://github.com/mouse3150/mouse3150.github.io/wiki/OD_TRIP%E6%95%B0%E6%8D%AE%E8%A7%84%E6%A0%BC)

### 4.配置Datax脚本
根据自己环境修改脚本：
* 数据库链接地址、用户名、密码及表名（与第2步建表名称一致）, jdbcUrl,password,username,table。
* csv数据位置:"path": ["D:/echarts/od_trip/normal_data.csv"],

### 5. 执行脚本
```
${DATAX_HOME}/bin/datax.py D:/datax.json
```
说明：运行需要python、java环境



Datax GitHub: https://github.com/alibaba/DataX