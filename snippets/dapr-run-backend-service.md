<!-- Dapr Components snippet -->
--8<-- [start:dapr-components]

=== "PowerShell"
    ```shell
    cd ~\TasksTracker.ContainerApps\TasksTracker.Processor.Backend.Svc

    dapr run `
    --app-id tasksmanager-backend-processor `
    --app-port $BACKEND_SERVICE_APP_PORT `
    --dapr-http-port 3502 `
    --scheduler-host-address "" `
    --app-protocol https `
    --resources-path "../components" `
    -- dotnet run --launch-profile https
    ```
=== "Bash"
    ```shell
    cd $PROJECT_ROOT/TasksTracker.Processor.Backend.Svc

    dapr run \
    --app-id tasksmanager-backend-processor \
    --app-port $BACKEND_SERVICE_APP_PORT \
    --dapr-http-port 3502 \
    --scheduler-host-address "" \
    --app-protocol https \
    --resources-path "../components" \
    -- dotnet run --launch-profile https
    ```

!!! note
    These commands disable the Dapr Scheduler, so a "Scheduler disabled" warning is expected. See the [Dapr scheduler issue](https://github.com/Azure/aca-dotnet-workshop/issues/168){target=_blank}.
--8<-- [end:dapr-components]
