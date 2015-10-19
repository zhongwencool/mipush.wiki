###1.检测定时任务是否存在
```erlang
-spec check_schedule_job_exist(pid(), string()) -> result().
%%JobID是任务id
check_schedule_job_exist(ConnID, JobID) -> result().
```

###2. 删除定时任务
```erlang
-spec del_schedule_job(pid(), string()) -> result().
%%JobID是任务id
del_schedule_job(ConnID, JobID) -> result().
```