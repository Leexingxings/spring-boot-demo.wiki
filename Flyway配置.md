pom.xml

```xml
<!--引入Flyway-->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
    <version>5.2.4</version>
</dependency>
<plugin>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-maven-plugin</artifactId>
    <version>5.2.4</version>
</plugin>
```

application.yml

```yml
spring:
    flyway:
        enabled: true
        baseline-on-migrate: true
```

| 名称 | 描述 |
| :-----: | :-----: |
| baseline-description | 对执行迁移时基准版本的描述 |
| baseline-on-migrate | 当迁移时发现母线schema非空，而且带有元数据的表时，是否自动执行基准迁移，默认false |
| baseline-version | 开始执行基准迁移是对现有的schema的版本打标签，默认值为1 |
| check-location | 检查迁移脚本的位置是否存在，默认false |
| clean-on-validation-error | 当发现校验错误时是否自动调用clean，默认false |
| enable | 是否开始Flyway，默认true |
| encoding | 设置迁移时的编码，默认utf-8 |
| ignore-failed-future-migration | 当读取元数据表时是否忽略错误的迁移，默认false |
| init-sqls | 当初始化好连接时要执行的sql |
| locations | 迁移脚本的位置，默认resources/db/migration |
| out-of-order | 是否允许无序的迁移，默认false |
| password | 目标数据库的密码 |
| placeholder-prefix | 设置每个placeholder的前缀，默认${ |
| placeholder-replacementplaceholders | 是否被替换，默认true |
| placeholders-suffix | 设置每个placeholder的后缀，默认} |
| placeholders.[placeholder name] | 设置placeholder的value |
| schemas | 设定需要flyway迁移的schema，大小写敏感，默认为连接默认的schema |
| sql-migration-prefix | 迁移文件的前缀，默认V |
| sql-migration-separator | 迁移脚本的文件名分隔符，默认__ |
| sql-migration-suffix | 迁移脚本的后缀，默认.sql |
| tableflyway | 使用的元数据表名，默认为schema_version |
| target | 迁移时使用的目标版本，默认为latest version |
| url | 迁移时使用的JDBC URL，如果没有指定的话，将使用配置的主数据源 |
| user | 迁移数据库的用户名 |
| validate-on-migrate | 迁移时是否校验，默认为true |


这里输入引用文本在/resources/db/migration/里添加对应的sql文件
- 例：V1547777716__AddFlyWayTest.sql

 :bowtie: 编译应用的时候会自动生成flyway_schema_history记录以及你要修改的数据表，可谓是一劳永逸！ :sparkles: 
