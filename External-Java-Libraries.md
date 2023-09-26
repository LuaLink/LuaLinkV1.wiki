# Adding External Java Libraries for Scripts

Starting from build [`15`](https://github.com/LuaLink/LuaLink/commit/65ce0ab517260daa099c6ef4522619c4e081def2), you can now add external Java libraries to your Lua scripts by specifying the libraries in a `libraries.json` file located in LuaLink's data directory.

## Configuration Example

```json
{
    "repositories": {
        "MavenCentral": "https://repo.maven.apache.org/maven2/"
    },
    "dependencies": [
        "com.github.stefvanschie.inventoryframework:IF:0.10.11"
    ]
}
```

In this example, we are adding the "InventoryFramework" library (`com.github.stefvanschie.inventoryframework`) version `0.10.11` from Maven Central repository.

## How to Use

1. Create a `libraries.json` file in your plugin's data directory.
2. Specify the repositories and dependencies you want to use in JSON format.

Make sure to restart the server for the changes to take effect. The server will download the specified libraries if they are not already present.

## Repositories

The `"repositories"` section allows you to define additional Maven repositories from which the server will download the specified dependencies.

## Dependencies

The `"dependencies"` section lists the libraries and their versions you want to use in your Lua scripts. Each entry follows the Maven coordinate format: `groupId:artifactId:version`.