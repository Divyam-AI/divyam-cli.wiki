Once installed, the `divyam` command should be available for running on a terminal.

The CLI is organized to work with commands and subcommands to manage various Divyam entities, like users, service accounts, and evals. It also provides a simple command-based chatbot to interact with Divyam.

To get help from any command, use the `--help` option.

For example:

```shell
divyam user --help

Usage: divyam user [--help] [COMMAND]
Manage users
      --help   display help message
Commands:
  ls      List users
  create  Create a user
  update  Update a user
  get     Get a specific user
```

This lists the subcommands available for user management.

To get help from the ls command, run:

```shell
divyam user ls --help

Usage: divyam user ls [--disable-tls-verification] [--help] [-p[=<password>]]
                      [-t[=<apiToken>]] [-e=<endpoint>]
                      [--format=<outputFormat>] -o=<orgId> [-u=<user>]
List users
      --disable-tls-verification
                         Disable TLS verification for non-production cases only
  -e, --endpoint=<endpoint>
                         The API endpoint base URL (e.g. https://api.divyam.ai)
      --format=<outputFormat>
                         output format. Valid values: TEXT, JSON, YAML
      --help             display help message
  -o, --org-id=<orgId>   The org id
  -p, --password[=<password>]
                         User password. Required if service account api token
                           is not provided.
  -t, --api-token[=<apiToken>]
                         Service account api token
  -u, --user=<user>      User email-id. Required if service account api token
                           is not provided.
```

To run a command, provide the appropriate arguments.

### Autocomplete

Use TAB to see commands and subcommands based on current context, and autocomplete them.

Type '--' + TAB to see what options are available.

### Authentication

The CLI supports authenticating as:

- Users - with user email and password. The `-u` and `-p` arguments provide the user email and password
- Service accounts - with Divyam API token. The `-t` option provides the service account token.

#### Secure credentials

The credentials can be provided with a prompt from the input stream:

```shell
# Lists the selectors for org id 10
divyam selector ls -e https://api.preprod.divyam.ai -u admin@dashboard.divyam.ai -p -o 10 
Enter value for --password (User password. Required if service account api token is not provided.)
```

```shell
# Lists the selectors for org id 10 using a service account
divyam selector ls -e https://api.preprod.divyam.ai -t -o 10
Enter value for --api-token (Service account api token): 
```

#### As command line arguments

```shell
# Lists the selectors for org id 10
divyam selector ls -e https://api.preprod.divyam.ai -u admin@dashboard.divyam.ai -p "********" -o 10
```

```shell
# Lists the selectors for org id 10 using a service account
divyam selector ls -e https://api.preprod.divyam.ai -t "*****" -o 10
```

### Divyam endpoint

The `-e` argument selects the Divyam endpoint the CLI interacts with. Supports:

- `http` for test or private installations
- `https` for secure public installations

For example:

```shell
divyam user ls -e https://api.preprod.divyam.ai -u admin@dashboard.divyam.ai -p -o 10 
```

### Authority/Host override
At times when using the cli with Divyam server behind a load balancer or proxy,
the expected DNS might not resolve from the machine running the CLI. In such
cases you can set the endpoint to the proxy/load balancer IP and use the
authority override option to specify the DNS (and or port) like so


For example:

```shell
divyam user ls -e https://10.0.0.4 --authority-override  api.preprod.divyam.ai \
 -u admin@dashboard.divyam.ai -p -o 10 
````

## Examples

### List all users

```shell
divyam user ls -e https://api.divyam.ai -u admin@dashboard.divyam.ai -p "*******" -o 10 
```

### Debug chat completions with custom payload

```shell
cat my-payload | divyam debug chat -e http://localhost:8888 -t "service-account-api-token"
```

You can pass custom headers using the -H option:
```shell
cat my-payload | divyam debug chat -e http://localhost:8888 \
-t "service-account-api-token" -H "Host: dev.divyam.ai" 
```

### Run chatbot

```shell
divyam chat -e http://localhost:8888 -t "service-account-api-token" \ 
--model-name gpt-4.1-mini --latency
```

You can pass custom headers using the -H option:
```shell
divyam chat -e http://localhost:8888 -t "service-account-api-token" \ 
--model-name gpt-4.1-mini --latency -H "Host: dev.divyam.ai" 
```

Add the `--debug` flag to show the response headers and payload:
```shell
divyam chat -e http://localhost:8888 -t "service-account-api-token" \ 
--model-name gpt-4.1-mini --latency --debug -H "Host: dev.divyam.ai"
```