* 上传到maven私有库
在本地maven的pom.xml中增加以下内容，其中url是本地私有库的url
```
<mirrors>
	<mirror>
		<id>****</id>
		<url>http://ip:port/nexus/content/groups/public</url>
		<mirrorOf>central</mirrorOf>
	</mirror>
</mirrors>
```
然后执行以下代码
```
mvn deploy:deploy-file -DgroupId=org.yx -DartifactId=sumk -Dversion=1.5.1 -Dpackaging=jar -Dfile=sumk-1.5.1.jar -Durl=http://**** -DrepositoryId=***
```