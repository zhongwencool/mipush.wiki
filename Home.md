### 一个简单的例子

```erlang
PushMsg = #{payload => <<"">>,
           regestricted_package_name => "yourapp.package_name",
           pass_through => 0,
           title => <<"小米App"/utf8>>,
           description => <<"测试描述"/utf8>>,
           notify_type => 1 bor 4,
           time_to_live => 1209500000,
           notify_id => 2,
           'extra.notify_effect' => "2",
           'extra.notify_foreground' => "1",
           'extra.sound_uri' => <<"android.resource://yourpath/raw/sound_file">>,
           'extra.intent_uri' => <<"intent://your_url#Intent;scheme=http;action=android.intent.action.VIEW;end">>},
       RegID1 = "your_regid_base64",
       RegID2 = "your_regid_base64",
       APIKey = "your_APIKey",
      {ok, Pid} = mipush:connect(#{auth_key => APIKey, name => push_one_msg_test}),
      R1 = mipush:push_to_regid(Pid, [RegID1, RegID2], Push, return),
      %% 在这里做大量的mipush订阅(topic/alias)/发单条消息/发多条消息/查看消息状态操作
      mipush:disconnect(Pid).
```