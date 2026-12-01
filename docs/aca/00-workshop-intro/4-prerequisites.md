---
title: Prerequisites
parent: Workshop Introduction
has_children: false
nav_order: 4
canonical_url: 'https://azure.github.io/aca-dotnet-workshop'
---

## Prerequisites

The workshop is divided into separate modules. Each module will guide you through building the solution code step-by-step. Ensure that you finish the modules in the right order as they have dependencies on each other.

!!! note
    Please follow these prerequisites exactly. We understand you have many choices in tooling and personal preferences. However, adhering closely to the workshop's approach increases the likelihood of your success with these labs.

Make sure you have your development environment set up and configured.

1. An Azure account with an active subscription - [Create an account for free](https://azure.microsoft.com/free/?ref=microsoft.com&utm_source=microsoft.com&utm_medium=docs&utm_campaign=visualstudio){target=_blank}
1. .NET SDK 11 (recommended), 10, 9, or 8 for the workshop lessons - [Install](https://dotnet.microsoft.com/download){target=_blank}. The three completed reference applications target .NET 11 and 10; use SDK 11 to build both, and install the .NET 10 runtime to run the .NET 10 target.
1. PowerShell 7.0 or higher version (For Windows Users only!) - [Install](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4#installing-the-msi-package){target=_blank}
   > [Do not use PowerShell 5.1!](https://github.com/Azure/aca-dotnet-workshop/issues/150){target=_blank}
   > If you are unsure which version of PowerShell is running, you can execute `$PSVersionTable.PSVersion` in a PowerShell terminal.
1. A local container runtime: [Docker Desktop - Install](https://docs.docker.com/desktop/){target=_blank}, or **WSL containers (`wslc`) on Windows** - [Install WSL](https://learn.microsoft.com/windows/wsl/install){target=_blank}. WSLC is included with WSL 2.9.3 or later; no separate installation is needed. Follow the setup for your choice below.
   > As of November 2024, Docker Desktop continues to be free for education purposes. Please consult the [Docker Desktop license agreement](https://docs.docker.com/subscription/desktop-license/) for any updates.
1. Visual Studio Code - [Install](https://code.visualstudio.com/){target=_blank}
1. VS Code Docker extension - [Install](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker){target=_blank}
1. Dapr CLI - [Install](https://docs.dapr.io/getting-started/install-dapr-cli/){target=_blank}, then initialize it using the instructions for your container runtime below.
1. VS Code Dapr extension. Depends on Dapr CLI - [Install](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-dapr){target=_blank}
1. Azure CLI - [Install](https://docs.microsoft.com/cli/azure/install-azure-cli){target=_blank}
1. Git CLI - [Install](https://git-scm.com){target=_blank}
1. (Optional) A REST client such as [Postman](https://www.postman.com/){target=_blank} or [Insomnia](https://insomnia.rest/){target=_blank} or similar.

### Local container and Dapr setup

=== "Docker Desktop"

    Install [Docker Desktop](https://docs.docker.com/desktop/){target=_blank} and start it. On Windows, follow the Docker Desktop installation instructions for its WSL 2 or Hyper-V backend. Initialize Dapr with:

    ```shell
    dapr init
    ```

    This creates the default Dapr components and local Redis container. See the [Dapr setup guide](https://docs.dapr.io/getting-started/install-dapr-selfhost/){target=_blank} for details.

=== "WSL containers (Windows)"

    If WSL is not installed, open PowerShell as administrator and run:

    ```powershell
    wsl --install
    ```

    Restart Windows when prompted. Then update WSL and verify that the version is 2.9.3 or later and that WSLC is available:

    ```powershell
    wsl --update
    wsl --version
    wslc version
    ```

    See the [WSL containers guide](https://learn.microsoft.com/windows/wsl/tutorials/wsl-containers){target=_blank} for installation and troubleshooting details. Once WSL and the Dapr CLI are installed, initialize Dapr and start Redis:

    ```powershell
    dapr init --slim
    wslc run -d --name workshop-redis -p 127.0.0.1:6379:6379 redis:7
    ```

    `dapr init --slim` installs the Dapr binaries but does not create containers or component files. WSLC is not a Docker daemon, so ordinary `dapr init` cannot use it to create those resources. The workshop uses Redis for local state and messaging; the Redis container above is for local development only and has no password. If port 6379 or the container name is already in use, resolve that conflict before starting it.

    Create the directory `%USERPROFILE%\.dapr\components` if it does not exist. If you already have Dapr components there, review them before making changes; do not overwrite existing configuration you want to keep. Create `statestore.yaml` in that directory:

    ```yaml
    apiVersion: dapr.io/v1alpha1
    kind: Component
    metadata:
      name: statestore
    spec:
      type: state.redis
      version: v1
      metadata:
      - name: redisHost
        value: localhost:6379
      - name: redisPassword
        value: ""
    ```

    Create `pubsub.yaml` in the same directory:

    ```yaml
    apiVersion: dapr.io/v1alpha1
    kind: Component
    metadata:
      name: pubsub
    spec:
      type: pubsub.redis
      version: v1
      metadata:
      - name: redisHost
        value: localhost:6379
      - name: redisPassword
        value: ""
    ```
Verify Redis with `wslc container list` and `wslc exec workshop-redis redis-cli ping` (expect `PONG`). To stop Redis, run `wslc stop workshop-redis`. To restart it, run `wslc start workshop-redis`.

    Start the placement service installed by slim initialization in a separate PowerShell terminal, and leave that terminal open while using Dapr:

    ```powershell
    & "$env:USERPROFILE\.dapr\bin\placement.exe" --port 6050 --listen-address 127.0.0.1 --healthz-listen-address 127.0.0.1 --metrics-listen-address 127.0.0.1
    ```

    Without it, Dapr repeatedly tries to connect to the default placement address. If ports 6050, 8201, 8080, or 9090 are in use, resolve the conflict before starting placement. The workshop's CLI examples disable the scheduler; Zipkin is optional.

    When finished, stop placement with Ctrl+C in its terminal. Stop and remove only the workshop Redis container with `wslc stop workshop-redis` and `wslc remove workshop-redis`; its data will be lost.

## Set up Git Repository & Variable Scripts

### Git Repository

This workshop typically spans several days. As such, you may close your tools, end CLI sessions, reboot, or simply want to persist working implementations in a repository as each module builds upon the one before it. A local Git repository can help.

- Open a command-line terminal and create this folder for the workshop, then switch to that folder.

    === "PowerShell"
        ```shell
        md TasksTracker.ContainerApps
        cd TasksTracker.ContainerApps
        ```
    === "Bash"
        ```shell
        mkdir TasksTracker.ContainerApps
        cd TasksTracker.ContainerApps
        export PROJECT_ROOT=$(pwd)
        ```

- Initialize the git repository.

    ```shell
    git init
    ```

- Use the `code` command to launch Visual Studio Code from that directory as shown:

    ```shell
    code .
    ```

- From VS Code's *Terminal* tab, select *New Terminal* to open a (PowerShell) terminal in the project folder *TasksTracker.ContainerApps*.

!!! note
    Throughout the documentation, we may refer to the *TasksTracker.ContainerApps* directory as *root* to keep documentation simpler.

- In the root create a `.gitignore` file. This ensures we keep our git repo clean of build assets and other artifacts.

    === ".gitignore"
        ```shell
        # Exclude build artifacts
        **/obj/
        **/bin/
        **/dist/
        ```

- Commit the `.gitignore` file.

    === "PowerShell"
        ```shell
        git add .\.gitignore
        git commit -m "Add .gitignore"
        ```
    === "Bash"
        ```shell
        git add ./.gitignore
        git commit -m "Add .gitignore"
        ```

### Set-Variables & Variables Script

=== "PowerShell"
    - In the root create a new file called `Set-Variables.ps1`.

    - Copy the [Set-Variables.ps1 script](../../aca/30-appendix/03-variables.md){target=_blank} into the newly-created `Set-Variables.ps1` file and save it.

    - Execute the script. You will do this repeatedly throughout the modules. The output of the script will inform you how many variables are written out. As we have not yet defined any variables, the output will indicate that the script has exited (without writing out to the file). This is intentional and expected at this stage.

        ```shell
        .\Set-Variables.ps1
        ```

    - Commit the `Set-Variables.ps1` file.

        ```shell
        git add .\Set-Variables.ps1
        git commit -m "Add Set-Variables.ps1"
        ```
=== "Bash"
    - In the root create a new file called `set_variables.sh`.

    - Copy the [set_variables.sh script](../../aca/30-appendix/03-variables.md){target=_blank} into the newly-created `set_variables.sh` file and save it.

    - Make it executable and execute the script. You will do this repeatedly throughout the modules. The output of the script will inform you how many variables are written out. As we have not yet defined any variables, the output will indicate that the script has exited (without writing out to the file). This is intentional and expected at this stage.

        ```shell
        chmod +x ./set_variables.sh
        ./set_variables.sh
        ```

    - Commit the `set_variables.sh` file.

        ```shell
        git add ./set_variables.sh
        git commit -m "Add set_variables.sh"
        ```

This completes the basic setup for Git and the variables to be used. You are ready to proceed to [Module 1](../01-deploy-api-to-aca/index.md)!

## Jump Ahead

If you don't want to build the solution code from scratch, you can clone the source code repository final version by utilizing below command, and you can use the modules to deploy Azure resources using the provided Azure CLI commands.

```shell
git clone https://github.com/Azure/aca-dotnet-workshop.git
```
