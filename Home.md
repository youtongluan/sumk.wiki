* **上传到maven私有库**<BR>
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

* **直接安装到本地**<BR>
&emsp;&emsp;如果没有安装maven私有库，也可以直接将sumk-{版本号}.jar复制到本地maven库（比如：E:\.m2\repository\org\yx\sumk\{版本号}）中，将sumk-{版本号}.jar文件中的“META-INF\maven\org.yx\sumk\pom.xml”解压到“sumk-{版本号}.jar”所在的文件夹下，并改名为“sumk-{版本号}.pom”。这样子，就可以用maven下载sumk.jar，以及它的依赖包