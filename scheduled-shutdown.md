Scheduling 
http://docs.celeryproject.org/en/latest/
```
res = shutdown.apply_async(('i-xxx'), queue='xxx', countdown=s_wait)
```
store res.id in ec2 tags to look up later. 
when shutdown is executed, remove the tag

Canceling Shutdown
http://stackoverflow.com/questions/8920643/cancel-an-already-executing-task-with-celery