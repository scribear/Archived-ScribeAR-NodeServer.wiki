- [Configuration](#configuration)
  - [Configuring Docker Containers](#configuring-docker-containers)
  - [Configuring Docker Compose Deployment](#configuring-docker-compose-deployment)
  - [Configuring Node Server](#configuring-node-server)
  - [Configuring Whisper Service](#configuring-whisper-service)
- [Model Implementations and Configuration](#model-implementations-and-configuration)
- [Authentication](#authentication)
- [Model Selection](#model-selection)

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
      docker run -p [YOUR PORT]:80 --env-file .env -v ./device_config.json:/app/device_config.json scribear-whisper-service-cpu:main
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

There are two files to configure whisper service, `.env` and `device_config.json`. `.env` configures the webserver whisper service uses while `device_config.json` configures the models a particular deployment of whisper service will support.

**.env Options**

| Option | Options | Default | Description |
| - | - | - | - |
| `LOG_LEVEL` | `info`, `debug`, `trace` | `info` | Sets the verbosity of logging. |
| `API_KEY` | `string` | `<empty string>` | The api key that must be passed to whisper-service in order to establish a connection. Should match `api_key=` url parameter for node server. |
| `HOST` | `string` | `127.0.0.1` | The socket the whisper service will bind to. Use `0.0.0.0` to make available to local network, `127.0.0.1` to localhost only. |
| `PORT` | `number` | `8000` | Port number that whisper service will listen for connections on. Should match the port node server is trying to connect to. |

**device_config.json**

When node server or a user connects to whisper service, they must specify a `model_key` (See [Model Selection](#model-selection)). This uniquely identifies a particular model implementation and configuration (See [Model Implementations and Configurations](#model-implementations-and-configuration)) to be run by whisper service. This is configured for each individual device whisper service runs on to account for various hardware capabilities. `device_config.json` configures this mappings from `model_key` to a implementation and configurations.

`device_config.json` is a JSON file (https://www.json.org/json-en.html). Think of it as a nested series of key-value
```json
{
  "model_key": {
    "display_name": "string",
    "description": "string",
    "implementation_id": "string",
    "implementation_configuration": {},
    "available_features": {}
  },
  ...Create as many as desired
}
```

* `model_key`
  * The unique identifier used by node server or ScribeAR to select which model whisper service should run.
  * These can be whatever string you'd like and you can define as many unique model_keys as you'd like.
* `display_name`
  * This is a friendly name that the ScribeAR frontend can display to the user.
* `description`
  * This is a description that the ScribeAR frontend can display to the user.
* `implementation_id`
  * This is a unique identifier that identifies the model implementation. 
  * See [Model Implementations and Configurations](#model-implementations-and-configuration) for a list of available implementations.
* `implementation_configuration`
  * This is a configuration object that configures a model implementation.
  * This is unique for each implementation.
  * See [Model Implementations and Configurations](#model-implementations-and-configuration) for the configuration options for your selected model implementation.
* `available_features`
  * This is an object that defines which features that this model supports.

Example config:
```json
{
  "mock_transcription_duration": {
    "display_name": "Sanity Test",
    "description": "Returns how many seconds of audio was received by whisper service.",
    "implementation_id": "mock_transcription_duration",
    "implementation_configuration": {},
    "available_features": {}
  },
  "faster-whisper:cpu-tiny-en": {
    "display_name": "Faster Whisper - tiny.en",
    "description": "Faster Whisper implementation of Open AI Whisper tiny.en model.",
    "implementation_id": "faster_whisper",
    "implementation_configuration": {
      "model": "tiny.en",
      "device": "cpu",
      "local_agree_dim": 2,
      "min_new_samples": 48000,
      "max_segment_samples": 480000
    },
    "available_features": {}
  }
}
```

# Model Implementations and Configuration

* Every model implementation (i.e. faster whisper, whisper.cpp) that whisper service supports is given an unique `implementation_id`. 
* Each model implementation has unique configuration options to tune its performance, accuracy, and more.

`mock_transcription_duration`
* This is a sanity check model implementation. It returns "transcripts" that say how many seconds of audio was received.
* Configuration:
  ```json
  {}
  ```
  * This implementation has no configurable options.

`faster_whisper`
* This uses Faster Whisper, an implementation of OpenAI's Whisper model. 
  * https://github.com/SYSTRAN/faster-whisper
* Configuration:
  ```json
  {
      "model": "string",
      "device": "string",
      "local_agree_dim": "number",
      "min_new_samples": "number",
      "max_segment_samples": "number"
  }
  ```
  * `model`
    * The CTranslate2 whisper model that Faster Whisper should use.
    * Models are automatically downloaded from HuggingFace: https://huggingface.co/Systran
    * Models can alos be loaded from a file path to a CTranslate2 model.
  * `device`
    * The device to run the model on.
    * Options are: `cpu`, `cuda`, `auto`
  * `local_agree_dim`
    * The number of times model needs to agree with itself on the same segment of audio in order for a transcription to be considered "final".
    * Must be an integer at least `1`.
  * `min_new_samples`
    * The minimum number of new audio samples to buffer before rerunning the model.
    * Running this more frequently means the model will be run more frequently, lowering latency but increasing resource usage.
    * Note currently audio is processed at 16,000 samples per second. So `min_new_samples: 16000` corresponds to running the model approximately every second. 
    * Must be an integer at least 1.
  * `max_segment_samples`
    * The maximum number of new audio samples a single run of the model is allowed to contain.
    * Note: Current whisper models can process a maximum of 30 seconds of audio
    * Must be an integer at least `min_new_samples`

# Authentication

* TODO: Explain node server and whisper service authentication

# Model Selection

* TODO: Explain model selection negotiation works (once implemented)
