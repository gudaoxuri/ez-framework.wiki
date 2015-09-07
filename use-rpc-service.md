Use RPC Service
===

## Introduction

RPC Service support 3 channels : HTTP、WebSocket、Cluster Event Bus， it can be based on annotations and direct coding.

## General use

Configuration by `config.json`:

        {
           //Support 2 services by default.
          "servers":{
             //Http service
            "publicServer": {
              "host": "0.0.0.0",
              "port": 8080,
              //Upload file base path
              "resourcePath":"c:/tmp/",
              //RPC service scan base path , if servicePath is com.project.service means system will scan com.project.service sub pacakge and filter has RPC annotation class
              "servicePath":"com.project.service",
              //public url prefix , don't need authentication
              "publicUriPrefix":"/public/",
              //if true , system will open RBAC service (Note: it will create some db tables)
              "authManage":true
            },
            //EventBus service,use cluster
            "clusterServer": {
              "host": "127.0.0.1",
              //some as publicServer.servicePath
              "servicePath":"com.project.service"
            }
          }
        }
Create PRC custom service to `com.project.service`,like this:

        //All RPC serivce must use @RPC annotation，it must assign base url
        @RPC("/a/b/c/")
        //Assign least one channel，Optional @HTTP @WEB_SOCKETS @EVENT_BUS
        @HTTP
        object DemoService{

          @POST("")
          def save(parameter: Map[String, String], body: Some_Object, req: Option[Req]): Resp[String] = {
          }

          @PUT(":id/")
          def update(parameter: Map[String, String], body: Some_Object, req: Option[Req]): Resp[String] = {
          }

          @DELETE(":id/")
          def delete(parameter: Map[String, String], req: Option[Req]): Resp[String] = {
          }

          @GET(":id/")
          def get(parameter: Map[String, String], req: Option[Req]): Resp[Some_Object] = {
          }

          @GET("page/:number/:size/")
          def page(parameter: Map[String, String], req: Option[Req]): Resp[PageModel[Some_Object]] = {
          }

        }

注解与方法形参要求：

* get(uri) 对应的方法签名为 def method(parameter: Map[String, String],inject:Option[Any]): Any
* post(uri) 对应的方法签名为 def method(parameter: Map[String, String], body: Any,inject:Option[Any]): Any
* put(uri) 对应的方法签名为 def method(parameter: Map[String, String], body: Any,inject:Option[Any]): Any
* delete(uri) 对应的方法签名为 def method(parameter: Map[String, String],inject:Any): Option[Any]

#### 注意
1. 确保一个类中不存在同名方法
1. 以 `:`  开头的路径表示一个正则，可以用`parameter`获取，如 `@GET("page/:number/:size/")` 中 `number=parameter("number")` 、`size=parameter("size")`
1. 系统不会自动加上 `/` 所以 `get(":id")`  与 `get(":id/")`  是两个不同的URL
1. 方法注解中的URL以 `/`  开头时会忽略RPC指定的根路径，如 `get("/:id/")` 对应的路径是 `/:id/` 而不是 `/a/b/c/:id/`
1. 由于jvm对泛型的擦除式处理会丢失实际类型，框架无法自动转型，只能处理为Map类型，需要手工使用 `JsonHelper.toGenericObject` 处理，如：

        @POST(uri = "/sale/inventories/")
        def uploadInventories(parameter: Map[String, String], body: List[Product_Listing_Upload_Inventory_VO], req: SReq): Resp[Void] = {
          val realBody=JsonHelper.toGenericObject[List[Product_Listing_Upload_Inventory_VO]](body)
        }

### 文件上传

从页面上发起`post`请求，`content-type`包含`multipart/form-data`时会调用上传功能，在服务端注册服务，接口参数中的`body`必须为`String` 表示上传文件的路径

## Independent use

### 开启RPC服务

    RPC.server.startup().<get|post|put|delete>[<请求数据类型>](<URI>, [<请求数据类型>] , {
        (parameter, body,inject) =>
            <业务方法>
        }
    ).shutdown()

### 使用注解注册服务

    RPC.server.startup().autoBuilding(<带注解的对象或base package>).autoBuilding(<带注解的对象或base package>).shutdown()


### 访问RPC服务（异步）

    RPC.client.startup().<get|post|put|delete>[<返回数据类型>](<URI>, [请求数据对象],[<返回数据类型>], {
        result =>
            <业务方法>
        }
    )

### 访问RPC服务（同步）

    RPC.client.startup().<get|post|put|delete>[<返回数据类型>](<URI>, [请求数据对象],[<返回数据类型>]):Option[Resp[<返回数据类型>])

*使用xml格式时需要setChannel(false)，<返回数据类型>为`scala.xml.Node`*

### 参数设置

* 端口：`RPC.<server|client>.setPort(<端口，默认8080>)`
* 主机：`RPC.<server|client>.setHost(<主机，默认0.0.0.0>)`
* 通道：`PC.<server|client>.setChannel(EChannel.<HTTP, EVENT_BUS, WEB_SOCKETS>)`
* 服务-前置执行方法 : `RPC.server.setPreExecuteInterceptor(method,uri,parameters,clientInterceptInfo => Resp[inject] )` ，仅当返回code="200"时才会往下执行，反之直接返回结果，可用于权限认证
* 服务-后置执行方法 :  `RPC.server.setPostExecuteInterceptor(Any =>  Any)` ，在主体方法执行完成后执行
* 服务-格式化URL : `RPC.server.setFormatUrl(String => String)`
* 服务-默认执行方法（所有业务方法都没有命中时执行） : `RPC.server.any(method,uri,parameters,body,inject => Resp[Any])`
* 服务-设置上传文件的根目录（仅Http通道有效） : `RPC.server.setRootUploadPath(rootUploadPath)`
* 客户端-前置执行方法 : `RPC.client.setPreExecuteInterceptor(method,uri,inject => Resp[clientInterceptInfo])` ，仅当返回code="200"时才会往下执行，反之直接返回结果
* 客户端-后置执行方法 :  `RPC.client.setPostExecuteInterceptor(method,uri => Unit )` ，在主体方法执行完成后执行

# 见测试代码（src.test.scala.com.ecfront.ez.framework.rpc）