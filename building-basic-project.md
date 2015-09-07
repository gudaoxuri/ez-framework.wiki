Building a basic project
===

1. Step 1 : Create a scala based project,this demo use maven building.The project structure like:

        demo_project
         -src
          -main
           -resources(3)
           -scala(2)
         -test
         -pom.xml(1)
1. Step 2 : Modify pom.xml(1) like this:

        <parent>
          <groupId>com.ecfront</groupId>
          <artifactId>ez-runable-parent</artifactId>
          <version>0.2.2</version>
         </parent>

        <properties>
            <mainClass>Startup</mainClass>
            <ez-framework.version>1.0.0-SNAPSHOT</ez-framework.version>
        </properties>

        <dependencies>
            <dependency>
                <groupId>com.ecfront</groupId>
                <artifactId>ez-framework</artifactId>
                <version>${ez-framework.version}</version>
            </dependency>
        </dependencies>

        <repositories>
            <repository>
                <id>staging</id>
                <url>https://oss.sonatype.org/content/groups/staging/</url>
                <snapshots>
                    <enabled>true</enabled>
                    <updatePolicy>always</updatePolicy>
                </snapshots>
            </repository>
            <repository>
                <id>offical</id>
                <name>Maven Official Repository</name>
                <url>http://repo1.maven.org/maven2</url>
                <snapshots>
                    <enabled>false</enabled>
                </snapshots>
            </repository>
        </repositories>
1. Step 3 : Create startup file to scala(2) use name like `Startup.scala` :

         import com.ecfront.ez.framework.EZStartup
         object Startup extends EZStartup{
           override protected def moduleName: String = "<Your app name>"
         }
1. Step 4 : Add `config.json` to resources(3),the file like this:

        {
          "servers":{
            "publicServer": {
              "host": "0.0.0.0",
              "port": 8080,
              "resourcePath":"c:/tmp/",
              "servicePath":"service",
              "publicUriPrefix":"/public/",
              "authManage":true
            }
        }
1. Step 5 (optional,if you want use storage OR distributed service) : Add `ez-config.properties` to resources(3),the file like this:

        ez_db_jdbc_driver=org.postgresql.Driver
        ez_db_jdbc_url=jdbc:postgresql://127.0.0.1:5432/demo
        ez_db_jdbc_username=postgres
        ez_db_jdbc_password=123456
        ez_db_pool_type=dbcp
        ez_redis_mode=Single
        ez_redis_urls=127.0.0.1:6379
1. Step 6 : Create `model` package and create a model use name like `BlogModel.scala`:

        @Entity("blogs")
        case class Blog() extends SecureModel {
          @Index
          @BeanProperty var title: String = _
          @Text
          @BeanProperty var body: String = _
        }
1. Step 7 : Create `serivce` package and create a service use name like `BlogService.scala`:

        @RPC("/blog/")
        @HTTP
        object BlogService extends JDBCService[Blog, Req] with SyncService[Blog, Req] {
          @POST("")
          def save(parameter: Map[String, String], body: Blog, req: Option[Req]): Resp[String] = {
            _save(body, req)
          }
          @GET(":id/")
          def get(parameter: Map[String, String], req: Option[Req]): Resp[Blog] = {
            _getById(parameter("id"), req)
          }
        }
1. Step 8 : Start by IDE or package jar(maven:package) than use `java -jar ...` when console print `EZ-Framework started.` means successful.
1. Step 9 : You can POST a blog (json format) to `http://127.0.0.1:8080/blog/` it will return the blog saved ID,than visit to `http://127.0.0.1:8080/blog/<ID>/` and fetch saved blog content.

## Enjoy!