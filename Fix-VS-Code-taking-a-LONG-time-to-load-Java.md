These are some things to check when VS Code takes a long time to start Java.  This happens on startup and when opening project folders.  Minutes is too long.

Of these steps, at Hackbots, antivirus, OneDrive, Google Drive, and Dropbox are usually not the problem.  At home, they could be.

**1. Make sure Windows Defender or other antivirus isn't scanning everything.** This is the most common cause. While it starts up, the language server and Gradle read thousands of small files: the WPILib JDK, GradleRIO, and every vendordep jar. Real-time scanning checks each one. Add exclusions for:
- `C:\Users\Public\wpilib\` (the WPILib install, including its JDK)
- `%USERPROFILE%\.gradle\` (Gradle caches and the daemon)
- Your robot project folder
- VS Code's workspace storage (`%APPDATA%\Code\User\workspaceStorage`, or the WPILib VS Code equivalent)

You may need someone with Administrator access to add these.

**2. Get the project out of OneDrive, Google Drive or Dropbox.** Many teams keep code in a synced Documents or Desktop folder. The sync client fights with the build folders the language server and Gradle keep writing to. Use a plain local folder like `C:\FRC\2027Robot` and let Git handle backup.

**3. Open only the robot project folder.** If you open a parent folder that holds several robot projects, or all of Documents, the language server imports every project it finds. Each extra VS Code window also runs its own language server.

**4. Give the language server more memory.** Its default heap is fairly small, and when it runs short it spends its time on garbage collection instead of real work. In VS Code settings (JSON), set:
```json
"java.jdt.ls.vmargs": "-XX:+UseParallelGC -XX:GCTimeRatio=4 -XX:AdaptiveSizePolicyWeight=90 -Dsun.zip.disableMemoryMapping=true -Xmx4G -Xms512m -Xlog:disable"
```
Use `-Xmx2G` or `-Xmx3G` on 8 GB laptops. This matters more once Build Season adds code and vendordeps.

**5. Use Hybrid launch mode.** With `"java.server.launchMode": "Hybrid"`, a lightweight server gives you syntax highlighting and basic editing right away while the full one loads in the background. You can start typing sooner, but errors and autocomplete still wait for the full server.

**6. Reset the language server's cache if it's corrupted.** Run **Java: Clean Java Language Server Workspace** from the Command Palette. A broken cache can force a full re-import on every launch. The first startup afterward will be slow, but later ones should be much faster.  Mr. Z is suspicious that changing branches can contribute to this, especially when two branches have wildly different code.

**7. Find out where the time actually goes.** While it starts, run **Java: Show Build Job Status** to see what it's working on. If it stays on Gradle import or synchronization, the slowdown is in Gradle (see items 1 and 2). If it's indexing, memory or the disk is the likely problem. **Java: Open Java Language Server Log File** shows timestamps for each step. A spinning hard drive instead of an SSD also makes a big difference here.

As your code grows during Build Season, more source files barely change startup time. Each new vendordep adds a little to the Gradle import, so keep only the ones you actually use.
