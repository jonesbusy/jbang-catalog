# JBang Catalog

A personal [JBang](https://www.jbang.dev/) catalog maintained by [@jonesbusy](https://github.com/jonesbusy).

## Available aliases

| Alias | Description | Requirements |
| --- | --- | --- |
| `oras-java-mcp` | Read-only stdio MCP server for inspecting OCI registries | Java 21+ |
| `lets-go-fitness-mcp` | Unofficial read-only stdio MCP server for the [Lets Go Fitness](https://www.letsgofitness.ch) class schedule ([lets-go-fitness-mcp](https://github.com/jonesbusy/lets-go-fitness-mcp)) | Java 21+ |
| `orasj` | Experimental Java ORAS CLI ([oras-java-cli](https://github.com/jonesbusy/oras-java-cli)) for OCI registries | Java 25+ |

## Run an alias

```bash
jbang --quiet oras-java-mcp@jonesbusy/jbang-catalog
```

The alias runs the prebuilt Quarkus runner JAR through JBang. Start it as a subprocess when configuring an MCP client.

Run the `orasj` CLI the same way, passing its commands and options after the alias:

```bash
jbang orasj@jonesbusy/jbang-catalog --help
jbang orasj@jonesbusy/jbang-catalog pull --output ./download localhost:5000/example:v1
```

The `orasj` alias runs the JAR attached to the [oras-java-cli GitHub release](https://github.com/jonesbusy/oras-java-cli/releases). To install it as a command on your `PATH`:

```bash
jbang app install orasj@jonesbusy/jbang-catalog
orasj --version
```

Run the Lets Go Fitness MCP the same way. The alias runs the runner JAR attached to the [lets-go-fitness-mcp GitHub release](https://github.com/jonesbusy/lets-go-fitness-mcp/releases). It is not affiliated with Lets Go Fitness:

```bash
jbang --quiet lets-go-fitness-mcp@jonesbusy/jbang-catalog
```

## MCP client configuration

For clients that launch MCP servers with a command and arguments:

```json
{
  "command": "jbang",
  "args": [
    "--quiet",
    "oras-java-mcp@jonesbusy/jbang-catalog"
  ]
}
```

> [!NOTE]
> MCP stdio servers must not write diagnostic output to standard output. The `--quiet` option is required for clean protocol communication.

You can also launch the published runner directly:

```bash
jbang --quiet io.github.jonesbusy:oras-java-mcp:0.0.1:runner
```

## OCI registry configuration

Pass registry-specific options to the server according to its MCP tools and resources. For a public registry such as Docker Hub, no credentials are normally required.

## Catalog format

Aliases are declared in [`jbang-catalog.json`](jbang-catalog.json). JBang resolves the GitHub repository catalog automatically from the `jbang-catalog` repository name.

## Prerequisites

- [JBang](https://www.jbang.dev/download/) installed and available on `PATH`
- Java 21 or newer (`oras-java-mcp`) or Java 25 or newer (`orasj`); JBang downloads a matching JDK when none is installed
