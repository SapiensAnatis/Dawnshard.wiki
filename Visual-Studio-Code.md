# Visual Studio Code

If you cannot use Visual Studio or JetBrains Rider, Visual Studio Code can work as an IDE using the following config files:

`launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Docker .NET Launch",
        "type": "docker",
        "request": "launch",
        "preLaunchTask": "docker-run: debug",
        "netCore": {
          "appProject": "${workspaceFolder}/DragaliaAPI/DragaliaAPI.csproj",
        }, 
      }
    ]
}
```

`tasks.json`:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "command": "dotnet",
            "type": "process",
            "args": [
                "build",
                "${workspaceFolder}/DragaliaAPI/DragaliaAPI.csproj",
                "/property:GenerateFullPaths=true",
                "/consoleloggerparameters:NoSummary;ForceNoAlign"
            ],
            "problemMatcher": "$msCompile"
        },
        {
            "type": "docker-build",
            "label": "docker-build: debug",
            "dependsOn": [
                "build"
            ],
            "dockerBuild": {
                "tag": "dragaliaapi:dev",
                "target": "base",
                "dockerfile": "${workspaceFolder}/DragaliaAPI/Dockerfile",
                "context": "${workspaceFolder}",
                "pull": true
            },
            "netCore": {
                "appProject": "${workspaceFolder}/DragaliaAPI/DragaliaAPI.csproj"
            }
        },
        {
            "type": "docker-run",
            "label": "docker-run: debug",
            "dockerRun": {
                "envFiles": ["${workspaceFolder}/.env"],
                "ports": [
                    {
                        "containerPort": 80,
                        "hostPort": 80,
                        "protocol": "tcp"
                    }
                ]
            },
            "dependsOn": [
                "docker-build: debug"
            ],      
            "netCore": {
                "appProject": "${workspaceFolder}/DragaliaAPI/DragaliaAPI.csproj",
                "enableDebugging": true
            },
        },
    ]
}
```