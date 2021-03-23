## 0.22

The build system has been reviewed :
- Build are triggered in a terminal to show the output
- there is no more the "Build" button in the bottom of the window
- A build task has been created `amigaassembly: build`. Type F1 and select to run this task.
- The launch parameter `"buildWorkspace": true,` is replaced by `"preLaunchTask": "amigaassembly: build"`