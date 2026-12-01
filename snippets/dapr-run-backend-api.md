<!-- Basic snippet -->
--8<-- [start:basic]
=== "PowerShell"
    ```shell
    cd ~\TasksTracker.ContainerApps\TasksTracker.TasksManager.Backend.Api
    
    dapr run `
    --app-id tasksmanager-backend-api `
    --app-port $API_APP_PORT `
    --dapr-http-port 3500 `
    --app-protocol https `
    --scheduler-host-address "" `
    --resources-path "$HOME\.dapr\components" `
    -- dotnet run --launch-profile https
    ```
=== "Bash"
    ```shell
    cd $PROJECT_ROOT/TasksTracker.TasksManager.Backend.Api
    
    dapr run \
    --app-id tasksmanager-backend-api \
    --app-port $API_APP_PORT \
    --dapr-http-port 3500 \
    --app-protocol https \
    --scheduler-host-address "" \
    --resources-path "$HOME/.dapr/components" \
    -- dotnet run --launch-profile https
    ```

!!! note
    The resources path is the default Dapr components directory; adjust it if Dapr was installed elsewhere. These commands disable the Dapr Scheduler, so a "Scheduler disabled" warning is expected. See the [Dapr scheduler issue](https://github.com/Azure/aca-dotnet-workshop/issues/168){target=_blank}.
--8<-- [end:basic]

<!-- Dapr Components snippet -->
--8<-- [start:dapr-components]
=== "PowerShell"
    ```shell
    cd ~\TasksTracker.ContainerApps\TasksTracker.TasksManager.Backend.Api
    
    dapr run `
    --app-id tasksmanager-backend-api `
    --app-port $API_APP_PORT `
    --dapr-http-port 3500 `
    --app-protocol https `
    --scheduler-host-address "" `
    --resources-path "../components" `
    -- dotnet run --launch-profile https
    ```
=== "Bash"
    ```shell
    cd $PROJECT_ROOT/TasksTracker.TasksManager.Backend.Api
    
    dapr run \
    --app-id tasksmanager-backend-api \
    --app-port $API_APP_PORT \
    --dapr-http-port 3500 \
    --app-protocol https \
    --scheduler-host-address "" \
    --resources-path "../components" \
    -- dotnet run --launch-profile https
    ```

!!! note
    These commands disable the Dapr Scheduler, so a "Scheduler disabled" warning is expected. See the [Dapr scheduler issue](https://github.com/Azure/aca-dotnet-workshop/issues/168){target=_blank}.
--8<-- [end:dapr-components]
