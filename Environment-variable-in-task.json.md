Now, the snap-init.py allows us to use environment variable to replace the value in task.json dynamically.

Take the following json file as an example. You can pass environment variables `NODE_NAME` and `DEPLOYMENT_ID` from kubernetes into the container ( snap ). The snap-init.py will do the work that replaces the variables.

```{json}
{
  "version": 1,
  "schedule": {
    "type": "simple",
    "interval": "10s"
  },
  "workflow": {
    "collect": {
      "metrics": {
        "/intel/docker/*": {}
      },
      "config": {
        "/intel/docker": {
          "procfs": "/proc_host"
        }
      },
      "tags": {
        "/intel": {
          "nodename": "<%= NODE_NAME =>",
          "deploymentId":"<%= DEPLOYMENT_ID =>" 
        }
      },
      "publish": []
    }
  }
}
```