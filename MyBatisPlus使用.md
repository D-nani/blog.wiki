引入依赖
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>3.1.1</version>
</dependency>
接口类继承 Iservice<实例类名>

接口实现类继承ServiceImpl<对应Mapper类,实体类>

mapper类继承BaseMapper<实体类>


注意：
实体类名与数据库不一致会导致错误，解决方法如下
1. 注解指定当前实体类对应的表名

2.可以在配置文件中加入全局配置


实体类继承了公共实体类会导致把父类字段加入sql
添加 tranient 关键字排除字段

