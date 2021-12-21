### Issues for visual code debugging
https://users.rust-lang.org/t/setting-up-a-generic-launch-json-for-rust-in-vscode-solved/20520.     
https://users.rust-lang.org/t/blog-post-using-rust-with-visual-studio-code/12274.    
Need to setup the launch.json file to below:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug",
            "program": "${workspaceRoot}/target/debug/${workspaceRootFolderName}",
            "args": [],
            "cwd": "${workspaceRoot}"
        }
    ]
}
```