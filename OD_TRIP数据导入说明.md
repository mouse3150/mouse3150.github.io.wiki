### 1. 修改Datax postgresqlwriter配置
${DATAX_HOME}/plugin/writer/postgresqlwriter/plugin.json
把“com.alibaba.datax.plugin.writer.postgresqlwriter.PostgresqlWriter”改成“com.alibaba.datax.plugin.writer.postgresqlwriter.PostgresqlWriterWithHolder”