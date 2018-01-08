# Maven Project Explorer View
### Basic view
1. Clone code from https://github.com/Microsoft/todo-app-java-on-azure.git
1. Open the cloned project.
1. Verify: 
    1. The project item is listed in sidebar.

### Open corresponding POM file
1. Right-click on project item
1. Click `Open POM file`
1. Verify: 
    1. It opens the correct POM file in editor.

### Generate Effective POM file
1. Right-click on project item
1. Click `Effective POM`
1. Verify: 
    1. It shows `Generating effective pom ...` in status bar during generating.
    1. Once the operation is over, message is cleaned from status bar, and it opens the Effective POM in editor.

1. Right-click on `pom.xml` in the file explorer view.
1. Click on `Effective POM`
1. Verify that it should have the same behaviour as above.

### Execute Maven goals
1. Right-click on project item
1. Click `clean`/`validate`/`compile`/`test`/`package`/`verify`/`install`/`site`/`deploy`.
1. Verify:
    1. It opens an integrated terminal and sends the corresponding maven command to the terminal.
    1. The maven command works.

### Execute custom goals
1. Right-click on project item
1. Click `Custom goals ... `
1. Select `New ...`, and input a valid string of goals, e.g. `clean package -DskipTests`, press `Enter`.
1. Verify: 
    1. It execute the corresponding maven command.

1. Right-click on project item again.
1. Verify: 
    1. The string(`clean package -DskipTests`) you input is listed as an entry in the dropdown list.
    1. By selecting it(`clean package -DskipTests`) , the same command can be executed again.

1. Right-click on project item again.
1. Select `Edit ...`
1. Verify:
    1. It should open a txt file contains a list of command history.
    1. By removing any line of command, and save the file, the corresponding command entry is removed from dropdown list of `Custom goals ...`.

# Maven Archetypes
### Generate project from maven archetypes
1. Right-click a target folder in file explorer view.
1. Click `Generate from Maven Archetype`.
1. Select the target folder in the popup dialog.
1. Verify:
    1. It should show a dropdown list of popular maven archetypes.
    1. The first item is `More ...`.

1. Select one of the listed archetype.
1. Verify: 
    1. It opens an integrated terminal, and navigates to the target folder you previously selected.
    1. It issues the corresponding maven command (archetype:generate) with correct parameters.
    1. You can interactively continue to fill in missing params in the terminal to complete the task.

### Update
1. Open command palatte
1. Find and select `Maven: Update Maven Archetype Catalog`.
1. Verify: 
    1. It shows `updating archetype catalog ...` in progress bar during updating.
    1. Once the operation is over, progress bar is cleaned.
    1. The `archetypes.json` file located in `$HOME/.vscode/extensions/eskibear.vscode-maven-<version>/resources` is updated.

# Multi-root Workspace Support
1. Clone code from https://github.com/spring-projects/spring-hadoop-samples.git
1. Clone code https://github.com/Microsoft/todo-app-java-on-azure.git
1. Open both above projects in the same VSCode windows under workspace features
1. Verify: 
    1. Projects are listed properly, grouped by root folder.

# Cross-platform Support
1. Open `User Settings`.
1. Check supported platforms and terminals in [README](https://github.com/Eskibear/vscode-maven/blob/develop/README.md)
1. Change value of `terminal.integrated.shell.windows/linux/osx` according to the targeted system and terminal.
1. Test `Custom goals ...`, `Generate project from Maven Archetype` and `Effective POM`.
1. Verify: 
    1. Commands can be successfully executed in above tasks.

# Non-in-PATH maven executable Support (including maven wrapper)
1. Open `User Settings`.
1. Change value of `maven.executable.path` according to the maven executable absolute path.
    * For maven executables, use path of `mvn` / `mvn.cmd`
    * For maven wrapper, use path of `mvnw` / `mvnw.cmd`
1. Test `Custom goals ...`, `Generate project from Maven Archetype` and `Effective POM`.
1. Verify: 
    1. Commands can be successfully executed in above tasks.

# For Telemetry 
1. After above tests, verify corresponding entries in Application Insight portal (vscode maven telemetry test).
2. Add setting `maven.enableStatistics: false`.
3. Execute same command again, it should not send usage data to Application Insight.
