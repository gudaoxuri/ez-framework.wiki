pom.xml instruction
===

    <!-- Using this parent can implement more than one accessibility,like auto import scala/logback/scalatest...,package jar with all dependencies and configs-->
    <parent>
      <groupId>com.ecfront</groupId>
      <artifactId>ez-runable-parent</artifactId>
      <version>0.2.2</version>
     </parent>

    <properties>
        <!--Startup class,it will package to manifest-->
        <mainClass>Startup</mainClass>
        <ez-framework.version>1.0.0</ez-framework.version>
    </properties>

    <dependencies>
        <!--ez-framework dependency-->
        <dependency>
            <groupId>com.ecfront</groupId>
            <artifactId>ez-framework</artifactId>
            <version>${ez-framework.version}</version>
        </dependency>
    </dependencies>
