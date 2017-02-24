1. 需要创建的项目里，增加plugin
`      <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-archetype-plugin</artifactId>
                <version>3.0.0</version>
            </plugin>
        </plugins>`
2. 项目根目录创建配置文件
archetype.properties
内容：
`excludePatterns=.project,.classpath,.idea/**,*.iml`
3. 执行创建命令
`mvn clean archetype:create-from-project -Darchetype.properties=archetype.properties`
4. check 
target/generated-sources/archetype
target/generated-sources/archetype/src/main/resources/archetype-resources
5. target/generated-sources/archetype 目录下执行 mvn install
6. target/generated-sources/archetype 目录下执行 mvn deploy 发布到线上


create from archetype：

`mvn archetype:generate -DarchetypeGroupId=com.xxx -DarchetypeArtifactId=web_api-archetype -DarchetypeVersion=1.0.0-SNAPSHOT -DgroupId=com.xxx -DartifactId=first_api -Dversion=1.0.0-SNAPSHOT -Dpackage=com.xxx.first_api -DarchetypeCatalog=local` 
