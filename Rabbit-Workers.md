## Lynxfall RabbitMQ Worker documentation

Lynxfall RabbitMQ workers are a easy and robust way of handling messages/background tasks/queues. 
It uses RabbitMQ for the actual queue system, Redis for returning data from the worker and some custom code to make everything work.

### Creating a worker

Creating a worker requires you to do three things:

1) A launcher file to run your worker
2) Actual tasks (called backends on Lynxfall) for your worker to run
3) Add tasks to it using add_rmq_task

The below sections will deal with creating these three things.

#### The Launcher File

For extra security, you will need to first make a random secret called the worker key. You can use any random string generator to do this. Note that if this key is ever cracked or leaked, attackers may be able to gain arbitary code execution on your worker, so keep the worker key safe, preferrably in a .env file

Next, create a file called rabbitmq_worker.py and put the following code in it:

```py

from lynxfall.rabbit.launcher import run
import aioredis
import aio_pika

async def on_startup(state, logger):
    state.redis = await aioredis.from_url(...)
    state.rabbit = await aio_pika.connect_robust(...)

async def on_prepare(state, logger):
    """Do any custom preparations here"""
    pass

async def on_stop(state, logger):
    """Do on stop stuff here"""
    pass

async def on_error(state, logger, message, exc, exc_type, exc_context):
    """Do something in error"""
    if exc_context == "th_ret_err"):
        return # This error is an extra error
    logger.exception()
  
run(
    worker_key = worker_key, 
    backend_folder = "my backend/tasks folder",
    on_startup = on_startup, 
    on_prepare = on_prepare, 
    on_stop = on_stop,
    on_error = on_error
)
```

Update the ...'s in the aioredis and aio_pika connection lines with your database details. Example below:

```py

state.redis = await aioredis.from_url('redis://localhost:12348', db = 1)
state.rabbit = await aio_pika.connect_robust(
    "amqp://meow:RABBITMQ_PWD@127.0.0.1/"
)
```


##### Explanation

on_startup - the function (coroutine) that is called right before the worker starts preparing and begins to actually run. This function must set state.rabbit and state.redis as seen above

on_prepare - the function (coroutine) that is called in right after all backends are loaded and prehooks and run but before tasks are created in the worker. Use this to do stuff like waiting for a discord bot to come ready etc. etc.

on_stop - the function (coroutine) that is called when the worker disconnects so you can close db connections. Note than redis and rabbitmq is already closed for you after on_stop is called

on_error - the function (coroutine) that is called on a task error

state - this contains the worker state. It is a singleton (meaning only one instance of it) and it carries all state for the worker including worker keys etc. All tasks are given state as the first argument (in the backend coroutine)

#### Tasks

Now that we know how to launch our worker, let’s make some actual tasks for it. To do so, make a file in the backend/tasks folder you provided in your launcher called task_name.py and put the following in it:

```py

from lynxfall.rabbit.core import *  # Critical import, this imports a lot of rabbitmq worker functions here

"""
State builtins (in the state parameter)
    - stats (lynxfall stats class)
    - rabbit (RabbitMQ connection)
    - redis (Redis connection)
"""

"""Main config class"""

class Config:
    queue = "queue_name" # Name of the queue that will call this task
    name = "Friendly Name" # Firendly name to use, displayed during worker start
    description = "Lorem ipsum..." # Description to use, hidden right now, but may be used in future
    ackall = False # Whether to ack all messages sent
    pre = None # What prehooks to run. These functions must be async, take no arguments and are run during worker start right before on_prepare is called

async def backend(state, json, **kwargs):
    """The actual code for your task"""
    pass
```

The backend coroutine is your actual tasks code and Config should be updated according to your task etc.

##### Default Admin Backend

By default, lynxfall provides an admin backend for debugging and running arbitrary code and this may not be wanted in production. To disable it, add ``monitor = False`` to the run function in your launcher. Note that a planned lynx monitoring daemon will require this backend to be on (monitor set to the default True).

#### Adding new tasks

Now, you need to actually use your new lynxfall backends with your application. Doing this is easy as well thanks to lynxfalls RabbitClient

```py

# In the beginning of your code

from lynxfall.rabbit.client import RabbitClient

# add_rmq_task is a fire and forget rmq task, with ret also gets a return from the worker, get ret is to get a return if waiting for return timed out

from lynxfall.rabbit.client.core import add_rmq_task, add_rmq_task_with_ret, rmq_get_ret
RabbitClient.setup(worker_key, redis, rabbit)

# To run a task, do this in your code (must be async)

await add_rmq_task(queue_name: str, data: dict, **meta) # For **meta, see https://github.com/Fates-List/lynxfall/blob/37ffac5820193843c7908547f8a35764bcdf85be/lynxfall/rabbit/client/core.py#L11
```

Note that the data dict is made into keyword arguments for your task