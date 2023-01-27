# Todo CLI

A command-line tool to manage your to-do list.

Team: Jiaoyang Xu, Linus Zhang, Mingzhou Yue, and Zhichen Ni (Team 111)

## Sub-project Details

1. [Requirements](Requirements)
2. [Analysis and Design](Analysis-and-Design)
3. [Implementation](Implementation)
4. [Testing](Testing)

## Sprints

* [Sprint 1](Sprint%201)
* [Sprint 2](Sprint%202)
* [Sprint 3](Sprint%203)
* [Sprint 4](Sprint%204)

## Usage Instructions

Before using this tool, you must have Java 18 or higher version installed on your computer if you choose to use the JVM version. For the native image, your computer must be running 64-bit Windows 10 or higher, or Linux.

To use this tool, download the compressed latest release and unzip it first, and then change the current directory to `bin` inside your decompressed files.

### Install auto-completion (Optional, for `bash`, `zsh`, and `fish` only)

For `bash`, `zsh`, and `fish`, you can generate auto-completion rules for this tool and install them.

To install, first, create an alias.

```bash
$ alias todo-cli="./<full path up to the todo-cli bin directory>/todo-cli-jvm"
```

Then, generate the auto-completion rules and install them. The below commands are for `bash`, you may need to change them for them to work on `zsh` or `fish`.

```bash
$ _TODO_CLI_COMPLETE=bash todo-cli > ~/todo-cli-completion.sh
$ echo source ~/my-program-completion.sh >> ~/.bashrc
```

### Enable the Cloud Functionality (Optional)

To accommodate privacy concerns, this tool is offline only by default, but should you choose to enable the cloud functionality, you can follow the steps below.

Firstly, create a configuration file `config.json` in the same directory of the tool's executable (`todo-cli-jvm`) with the following content but change the server URL to that of your own server if you want

```json
{
    "enabled": true,
    "serverUrl": "http://4.205.20.211",
    "userCredential": null
}
```

Then create your account by the following command.

```bash
$ ./todo-cli-jvm sign-up
```

Finally, after sign-up, open `config.json` and replace the `null` placeholder after `userCredential` with the following:

```json
{
    "userName": "<your user name>",
    "password": "<your password>"
}
```

### Usages

Now you are ready to use this tool, here is a short list of available commands

```
add-category        Add a todo category.
add-item            Add a todo item to a pre-existing category.
delete-category     Delete a todo category and all items under it.
delete-item         Delete a todo item.
modify-item         Modify a todo item.
modify-category     Modify a todo category.
list-categories     Display todo categories.
list-items          List all todo items under a category.
sync-from-server    Synchronize all categories and items from the server to local.
sign-up             Create an account for synchronization.
generate-completion Generate a tab-complete script for the given shell
```

For detailed usage, please check [Detailed Usage](https://git.uwaterloo.ca/team-111/todo-cli/-/wikis/Detailed-Usage).

## Acknowledgement

This project uses the following third-party libraries/tools

- [Clikt](https://ajalt.github.io/clikt/)
- [Mordant](https://ajalt.github.io/mordant/)
- [Exposed](https://github.com/JetBrains/Exposed)
- [Ktor](https://ktor.io/)
- [SQLite JDBC Driver](https://github.com/xerial/sqlite-jdbc)
- [Kotlin Serialization](https://github.com/Kotlin/kotlinx.serialization)
- [GraalVM](https://www.graalvm.org/)