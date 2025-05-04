- [Configuration](#configuration)
  - [Configuring Docker Containers](#configuring-docker-containers)
  - [Configuring Docker Compose Deployment](#configuring-docker-compose-deployment)
  - [Configuring Node Server](#configuring-node-server)
  - [Configuring Whisper Service](#configuring-whisper-service)
- [Authentication](#authentication)
- [Model Selection](#model-selection)
- [Model Implementations and Configuration](#model-implementations-and-configuration)

# Configuration

## Configuring Docker Containers

The node server and whisper service Docker containers support all of the same options as detailed in [Configuring Node Server](#configuring-node-server) and [Configuring Whisper Service](#configuring-whisper-service) with the following exceptions:

* For node server and whisper service
  * `HOST` and `PORT` are disabled.
    * Docker will expose the service on all hosts the Docker daemon is configured to use. Modify the daemon to change which hosts are used.
    * To select which port to use, publish a port when starting the Docker container
      ```
      docker run -p [YOUR PORT]:80 --env-file .env scribear-node-server:main
      ```
      ```
      docker run -p [YOUR PORT]:80 --env-file .env scribear-whisper-service:main
      ```

## Configuring Docker Compose Deployment

When deploying with Docker compose, the node server and whisper service containers are configured the same way the containers themselves are configured (See [Configuring Docker Containers](#configuring-docker-containers)) with the following exceptions:

* `WHISPER_SERVICE_ENDPOINT` for node server is automatically generated using `API_KEY`.
* `NODE_PORT` is added to automatically select the port Docker exposes node server on.
* `FRONTEND_PORT` is added to automatically select the port Docker exposes the frontend on.

## Configuring Node Server

Node server is configured using environment variables defined in `.env`.

| Option | Values | Default | Description |
| - | - | - | - |
|**Runtime Options**|||
| `NODE_ENV` | `development`, `production`, `test` | `production` | Indicates the environment service is running in. |
| `LOG_LEVEL` | `error`, `warn`, `info`, `debug`, `trace`, `silent` | `info` | Sets the verbosity of logging. |
|**Server Options**|||
| `HOST` | `string` | `127.0.0.1` | The socket the node server will bind to. Use `0.0.0.0` to make available to local network, `127.0.0.1` to localhost only. |
| `PORT` | `number` | `8080` | Port number that node server will listen for connections on. Should match the port node server is trying to connect to. |
| `CORS_ORIGIN` | `string` | `*` | Cors origin configuration for node server. |
| `SERVER_ADDRESS` | `string` | `127.0.0.1:8080` | Address the node server is reachable at. Used for ScribeAR QR code to allow other device to connect. |
| `USE_HTTPS` | `boolean` | `false` | Whether to use HTTPS or not |
| `KEY_FILEPATH` | `string` | Required if `USE_HTTPS=true`, no default value | File path to the private key file for use in when `USE_HTTPS` is set to `true` |
| `CERTIFICATE_FILEPATH` | `string` | Required if `USE_HTTPS=true`, no default value | File path to the certificate file for use in when `USE_HTTPS` is set to `true` |
|**Whisper Service Options**|||
| `WHISPER_SERVICE_ENDPOINT` | `string` | Required, no default value | Websocket address for whisper service endpoint. Should be in the format: <br> `ws://${ADDRESS}:${PORT}/whisper?api_key=${API_KEY}` <br> ADDRESS is the address or ip of the whisper service. For an all-in-one deployment, this is `127.0.0.1` (localhost). <br> `PORT` is the port the whisper service is listening on. This should match what the whisper service is configured to use. <br> `API_KEY` is the api key for the whisper service. This should match what the whisper service is configured to use. |
| `WHISPER_RECONNECT_INTERVAL` | `number` | `1` | Number of seconds to wait before attempting to reconnect to whisper service. Server implements exponential backoff, so interval will double each time connection fails up to a maximum of 30 seconds. |
|**Authentication Options**|||
| `REQUIRE_AUTH` | `true`, `false` | `true` | If `true`, requires authentication to connect to node server api, otherwise no authentication is used. See [Authentication](#authentication) for details. |
| `SOURCE_TOKEN` | `string` | Required if `REQUIRED_AUTH=true`, no default value | The key used by frontend to connect as audio source. See [Authentication](#authentication) for details. |
| `ACCESS_TOKEN_REFRESH_INTERVAL_SEC` | `number` | Required if `REQUIRED_AUTH=true`, no default value | Number of seconds to wait before generating a new refresh token. See [Authentication](#authentication) for details. |
| `ACCESS_TOKEN_BYTES` | `number` | Required if `REQUIRED_AUTH=true`, no default value | The number of random bytes used to generate access tokens |
| `ACCESS_TOKEN_VALID_PERIOD_SEC` | `number` | Required if `REQUIRED_AUTH=true`, no default value | Number of seconds a newly generated refresh token is valid for. See [Authentication](#authentication) for details. |
| `SESSION_TOKEN_BYTES` | `number` | Required if `REQUIRED_AUTH=true`, no default value | The number of random bytes used to generate session tokens |
| `SESSION_LENGTH_SEC` | `number` | Required if `REQUIRED_AUTH=true`, no default value | Number of seconds a newly generated session token is valid for. See [Authentication](#authentication) for details. |

## Configuring Whisper Service

| Option | Options | Default | Description |
| - | - | - | - |
| `LOG_LEVEL` | `info`, `debug`, `trace` | `info` | Sets the verbosity of logging. |
| `API_KEY` | `string` | `<empty string>` | The api key that must be passed to whisper-service in order to establish a connection. Should match `api_key=` url parameter for node server. |
| `HOST` | `string` | `127.0.0.1` | The socket the whisper service will bind to. Use `0.0.0.0` to make available to local network, `127.0.0.1` to localhost only. |
| `PORT` | `number` | `8000` | Port number that whisper service will listen for connections on. Should match the port node server is trying to connect to. |

# Authentication

* TODO: Explain node server and whisper service authentication

# Model Selection

* TODO: Explain how a particular model is selected by user (once this is implemented)

# Model Implementations and Configuration

* TODO: List model implementations and their configuration options

