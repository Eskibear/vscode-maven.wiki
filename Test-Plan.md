## Maven Project Explorer View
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

