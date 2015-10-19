###1.订阅RegId的标签
```erlang
-spec subscribe_topic(pid(), registration_id(), string(), 'undefined'|string(), return|no_return) -> ok|result().
%% ConnPID 为connect/1返回
%% RegisterID用户的注册号
%% Topic 用户需要订阅的主题string()
%% Category 类别string()
%% ReturnType = no_return 时异步发送，返回ok.在需要连续大量请求时使用，追求快，错误由connect/1时定义的err_callback函数处理（这个要自己构建适当的queue队列，控制请求量)
%%ReturnType = return 时为同步发送，每次请求后会得到当次结果
subscribe_topic(ConnID, RegisterID, Topic, Category, ReturnType) -> ok|result().
```
###2.取消订阅RegId的标签
```erlang
-spec unsubscribe_topic(pid(), registration_id(), string(), return|no_return) -> ok|result().
%% ConnPID 为connect/1返回
%% RegisterID用户的注册号
%% Topic 用户需要取消订阅的主题string()
%%ReturnType同上
unsubscribe_topic(ConnPID, RegisterID, Topic, ReturnType) -> ok|result().
```
###3.获取一个应用的某个用户目前订阅的所有Topic
```erlang
-spec get_all_topic(pid(), registration_id(), string()) -> ok.
%% ConnPID 为connect/1返回
%% RegisterID用户的注册号
%% AppName 在小米官网上使用的AppName string()
%%ReturnType同上
get_all_topic(ConnPID, RegisterID, APPName) -> ok|result().
```
###4.订阅Regid的Aliases
```erlang
-spec subscribe_alias(pid(), registration_id(), string(), [alias()], return|no_return) -> ok.
%%类似subscribe_topic/5
subscribe_alias(ConnPID, RegisterID, Topic, Aliases, ReturnType) ->ok|result().
```
###5.取消订阅RegId的Aliases
```erlang
-spec unsubscribe_alias(pid(), registration_id(), string(), [alias()], return|no_return) -> ok.
%%类似subscribe_topic/4
unsubscribe_alias(ConnPID, RegisterID, Topic, Aliases, ReturnType) -> ok|result().
```
###6.获取一个应用的某个用户目前设置的所有Alias
```erlang
-spec get_all_alias(pid(), registration_id(), string()) -> ok.
%%类似get_all_topic/3
get_all_alias(ConnPID, RegID, APPName) -> ok|result().
```