<!-- Basic snippet -->
--8<-- [start:basic]

=== "PowerShell"
    ```shell
    cd ~\TasksTracker.ContainerApps\TasksTracker.WebPortal.Frontend.Ui

    dapr run `
    --app-id tasksmanager-frontend-webapp `
    --app-port $UI_APP_PORT `
    --dapr-http-port 3501 `
    --app-protocol https `
    --scheduler-host-address "" `
    --resources-path "$HOME\.dapr\components" `
    -- dotnet run --launch-profile https
    ```
=== "Bash"
    ```shell
    cd $PROJECT_ROOT/TasksTracker.WebPortal.Frontend.Ui

    dapr run \
    --app-id tasksmanager-frontend-webapp \
    --app-port $UI_APP_PORT \
    --dapr-http-port 3501 \
    --app-protocol https \
    --scheduler-host-address "" \
    --resources-path "$HOME/.dapr/components" \
    -- dotnet run --launch-profile https
    ```

!!! note
    The resources path is the default Dapr components directory; adjust it if Dapr was installed elsewhere. These commands disable the Dapr Scheduler, so a "Scheduler disabled" warning is expected. See the [Dapr scheduler issue](https://github.com/Azure/aca-dotnet-workshop/issues/168){target=_blank}.
--8<-- [end:basic]
