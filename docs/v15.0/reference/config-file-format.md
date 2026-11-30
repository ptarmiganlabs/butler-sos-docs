# Config File Format

The config file is the heart of Butler SOS. All settings must be defined in the config file—runtime errors are likely to occur otherwise.

::: tip
The config file uses YAML notation. The file name must end in `.yaml`.
:::

If Butler SOS finds a problem in the config file when it starts, it prints a report naming each setting, its line in the file and what is allowed, and does not start. See [Config File Verification](/v15.0/getting-started/setup/verify-config-file) for how to read that report, and for checking a file with `--check-config` before you use it.

A sample config file is included in the release ZIP files, and also [available on GitHub](https://raw.githubusercontent.com/ptarmiganlabs/butler-sos/master/src/config/production_template.yaml).

## Important Notes

- Topic names (e.g. `Butler-SOS.logLevel`) are case sensitive
- First time Butler SOS starts, it checks if the specified InfluxDB database exists. If not, it creates the database along with a default InfluxDB retention policy based on the time period set in the config file
- **Conditional validation**: Starting with Butler SOS 12.0.0, configuration settings for disabled features are not validated for format or types. This means you can leave placeholder values for features you have disabled without getting validation errors
- **Optional lists can be left empty**: Starting with Butler SOS 15.1.0, an optional list setting whose entries are all commented out, as many are in the config template, means "nothing configured". See [Optional list settings can be left empty](/v15.0/getting-started/setup/verify-config-file#optional-list-settings-can-be-left-empty)

## Interval settings

::: info Changed in 15.4.0
Before Butler SOS 15.4.0, a value of `0`, a negative number, or a very large number, for example one with a few zeros too many, was accepted. The timer that uses the value then ran every millisecond, not at the interval meant. Depending on the setting, that meant polling the Qlik Sense servers' APIs, or writing to InfluxDB, a thousand times a second.
:::

Several config settings say how often Butler SOS does something, in milliseconds. The largest delay a timer can have is 2,147,483,647 milliseconds, about 24.8 days.

These settings must be between **1000** (1 second) and **2147483647** (about 24.8 days):

| Setting                                                                      | What it sets                                                |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `Butler-SOS.serversToMonitor.pollingInterval`                                | How often the Qlik Sense servers' health API is polled      |
| `Butler-SOS.userSessions.pollingInterval`                                    | How often user sessions are polled                          |
| `Butler-SOS.appNames.extractInterval`                                        | How often app names are read from Qlik Sense                |
| `Butler-SOS.qlikSenseEvents.influxdb.writeFrequency`                         | How often event counts are written to InfluxDB              |
| `Butler-SOS.userEvents.udpServerConfig.queueMetrics.influxdb.writeFrequency` | How often user-event queue metrics are written to InfluxDB  |
| `Butler-SOS.logEvents.udpServerConfig.queueMetrics.influxdb.writeFrequency`  | How often log-event queue metrics are written to InfluxDB   |
| `Butler-SOS.auditEvents.queue.queueMetrics.influxdb.writeFrequency`          | How often audit-event queue metrics are written to InfluxDB |

The write frequencies of the audit event destinations, `Butler-SOS.auditEvents.destination.<influxdb, parquet or qvd>.<metadata or objectdata>.writeFrequency`, can still be `0`, which turns their timed writes off. They can't be larger than 2147483647.

A value outside the range is reported when Butler SOS starts, or when you run it with `--check-config`, with its line in the config file:

```
Config file /opt/butler-sos/config/production.yaml has 2 problems:

  line 590, col 9  Butler-SOS.appNames.extractInterval
                   is 6000000000, but must be at most 2147483647.

  line 606, col 9  Butler-SOS.serversToMonitor.pollingInterval
                   is 0, but must be at least 1000.
```

A setting in a section that is turned off, for example `userEvents` with `enable: false`, is not checked this closely.

Intervals from the config template (between 20 and 60 seconds), or anything from one second up, need no change. **Before upgrading,** you can run the new version with `--check-config` against your config file. A setting outside the range is reported, and Butler SOS would not start with it until it is fixed.

## Configuration Sections

### Top Level Settings

| Parameter       | Description                                                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `logLevel`      | The level of detail in logs. Possible values: `silly`, `debug`, `verbose`, `info`, `warn`, `error` (in order of decreasing detail) |
| `fileLogging`   | `true`/`false` to enable/disable logging to disk file                                                                              |
| `logDirectory`  | Folder where log files are stored. A relative path (default `log`) starts from the Butler SOS folder; a full path is used as given. See [Where log files go](/v15.0/getting-started/setup/logging#where-log-files-go) |
| `anonTelemetry` | Can Butler SOS share anonymous data about itself with the Butler SOS project? More info in [telemetry docs](/v15.0/about/telemetry) |

---

### Butler-SOS.crashFile

Controls whether Butler SOS creates crash dump files when it encounters unrecoverable errors. See [Crash Dump](/v15.0/getting-started/setup/crash-dump) for full details.

| Parameter | Default | Description |
|---|---|---|
| `crashFile.enable` | `true` | Master switch — set to `false` to disable crash dump creation entirely |
| `crashFile.crashFileDirectory` | `./crash_dumps` | Directory where crash files are written. Relative paths are resolved from Butler SOS's working directory; absolute paths are supported |
| `crashFile.crashFileCreateJson` | `true` | When `true`, creates a machine-readable JSON crash dump file |
| `crashFile.crashFileCreateText` | `true` | When `true`, creates a human-readable plain-text crash dump file |

---

### Butler-SOS.auditEvents

Selected settings for the Audit.qs ingest API and its destination writers.

See these pages for full behavior details:

- [Audit Events API](/v15.0/reference/audit-events-api)
- [Audit.qs Version Compatibility](/v15.0/reference/audit-qs-version-compatibility)
- [Audit Event Destinations](/v15.0/reference/audit-destinations/)
- [JSON Object Data](/v15.0/reference/audit-destinations/json/object-data)
- [Screenshot Downloads](/v15.0/reference/audit-destinations/png/downloads)

| Parameter | Default | Description |
| --- | --- | --- |
| `auditEvents.enable` | — | Enable the Audit.qs HTTP ingest API |
| `auditEvents.apiToken` | — | Optional bearer token required by `POST /api/v1/audit-event` and `GET /api/v1/test-connection` when configured |
| `auditEvents.destination.enable` | — | Enable writing accepted audit events to configured destinations |
| `auditEvents.destination.type` | — | Comma-delimited list of active audit destination writers. Implemented values include `influxdb`, `parquet`, `qvd`, and `json` |
| `auditEvents.destination.json.objectdata.enable` | — | Enable dedicated per-event JSON files for `payload.event.objectData` |
| `auditEvents.destination.json.objectdata.exportDirectory` | `audit-events/json` | Directory where JSON object-data files are written |
| `auditEvents.destination.json.objectdata.staticTags` | `null` | Optional static tags added to each JSON object-data file |

The JSON `objectdata` destination writes each event immediately. It does not use `maxBatchSize` or `writeFrequency` settings.

---

### Butler-SOS.configVisualisation

Settings for Butler SOS' web-based configuration visualization feature.

| Parameter   | Description                                                                                                           |
| ----------- | --------------------------------------------------------------------------------------------------------------------- |
| `enable`    | Should Butler SOS' config file be visualized in a web UI? `true`/`false`                                              |
| `host`      | Hostname or IP address where the web server will listen. Should be `localhost` or the host's IP address in most cases |
| `port`      | Port where the web server will listen. Change if port 3100 is already in use                                          |
| `obfuscate` | Should the config file shown in the web UI be obfuscated? `true`/`false`                                              |

---

### Butler-SOS.systemInfo

Control whether Butler SOS gathers detailed system information about the host it's running on.

When enabled, Butler SOS uses the underlying `systeminformation` npm package which executes various OS commands to gather detailed host information. In some enterprise environments, these commands may be flagged as suspicious by security monitoring tools.

| Parameter | Description                                                                                                                                                                                                                                                                                                                                                    |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enable`  | Should Butler SOS gather detailed system information? `true`/`false`. **Default: true**. Set to `false` in security-sensitive environments where OS command execution is restricted. Note that [telemetry](/v15.0/about/telemetry) requires system information to be enabled—Butler SOS will refuse to start if telemetry is enabled but systemInfo is disabled |

---

### Butler-SOS.heartbeat

Heartbeats can be used to send "I'm alive" messages to some other tool, e.g., an infrastructure monitoring tool. The concept is simple: The remoteURL will be called at the specified frequency. The receiving tool will then know that Butler SOS is alive.

| Parameter   | Description                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `enable`    | Should heartbeats be sent to some URL, indicating that Butler SOS is alive and well? `true`/`false`                          |
| `remoteURL` | URL that will be called for heartbeats                                                                                       |
| `frequency` | How often should heartbeats be sent? Format according to [later.js parser](https://bunkat.github.io/later/parsers.html#text) |

---

### Butler-SOS.dockerHealthCheck

Docker health checks are used when running Butler SOS as a Docker container. The Docker engine will call the container's health check REST endpoint with a set interval to determine whether the container is alive/well or not.

If you are _not_ running Butler SOS in Docker you can disable this feature.

| Parameter | Description                                                                                                                                |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `enable`  | Should a Docker healthcheck endpoint be created within Butler SOS? Set to `false` if _not_ running Butler SOS under Docker. `true`/`false` |
| `port`    | Port the healthcheck should use. Usually 12398, but might need to be changed if several Butler instances run on the same server            |

---

### Butler-SOS.uptimeMonitor

| Parameter                                               | Description                                                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `enable`                                                | Should messages with Butler SOS uptime and memory usage be written to console and logs? `true`/`false`                               |
| `frequency`                                             | How often should uptime messages be written? Format according to [later.js parser](https://bunkat.github.io/later/parsers.html#text) |
| `logLevel`                                              | At what log level should uptime messages appear? Possible values: `silly`, `debug`, `verbose`, `info`, `warn`, `error`               |
| `storeInInfluxdb.butlerSOSMemoryUsage`                  | Should data on Butler SOS' own memory use be stored in InfluxDB? `true`/`false`                                                      |
| `storeInInfluxdb.instanceTag`                           | Tag used to differentiate data from multiple Butler SOS instances                                                                    |
| `storeNewRelic.enable`                                  | Should uptime data be sent to New Relic? `true`/`false`                                                                              |
| `storeNewRelic.destinationAccount`                      | Array of New Relic account names to which uptime data will be sent                                                                   |
| `storeNewRelic.metric.dynamic.butlerMemoryUsage.enable` | Should Butler SOS memory metrics be sent to New Relic? `true`/`false`                                                                |
| `storeNewRelic.metric.dynamic.butlerUptime.enable`      | Should Butler uptime be sent to New Relic? `true`/`false`                                                                            |
| `storeNewRelic.attribute.static`                        | Array of attributes added to all uptime metrics sent to New Relic                                                                    |
| `storeNewRelic.attribute.dynamic.butlerVersion.enable`  | Should uptime metrics be tagged with Butler SOS version number? `true`/`false`                                                       |

---

### Butler-SOS.thirdPartyToolsCredentials

| Parameter                 | Description                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------- |
| `newRelic`                | Array of credentials for New Relic accounts to which data should be sent                                |
| `newRelic[].accountName`  | Name of New Relic account. This is a "friendly name" used within Butler SOS to identify each NR account |
| `newRelic[].insertApiKey` | Insert API key associated with the NR account. Get this from the NR account's settings page             |
| `newRelic[].accountId`    | New Relic account ID. Get this from the NR account's settings page                                      |

---

### Butler-SOS.qlikSenseEvents

Shared settings for user and log events, including InfluxDB write frequency and event counter configuration.

| Parameter | Description |
| --------- | ----------- |
| `influxdb.enable` | Should summary (counter) of user/log events, and rejected events be stored in InfluxDB? `true`/`false` |
| `influxdb.writeFrequency` | How often (milliseconds) should event counts be written to InfluxDB? 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `eventCount.enable` | Should event count be stored in InfluxDB? `true`/`false` |
| `eventCount.influxdb.measurementName` | Name of the InfluxDB measurement where event count is stored (default: `event_count`) |
| `eventCount.influxdb.tags` | Tags added to the data before it's stored in InfluxDB |
| `rejectedEventCount.enable` | Should rejected events be counted and stored in InfluxDB? `true`/`false` |
| `rejectedEventCount.influxdb.measurementName` | Name of the InfluxDB measurement where rejected event count is stored (default: `rejected_event_count`) |

---

### Butler-SOS.userEvents

Track individual users opening/closing apps and starting/stopping sessions. Requires log appender XML file(s) to be added to Sense server(s).

Butler SOS uses an internal message queue to handle incoming user events. This ensures that a sudden burst of events doesn't overwhelm the server or the destination database.

| Parameter                                       | Description                                                                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `enable`                                        | Should Butler SOS track detailed user events (session start/stop, connection open/close)? `true`/`false`                              |
| `excludeUser`                                   | Array of users (directory/userId pairs) that should be disregarded when user events arrive from Sense                                 |
| `udpServerConfig.serverHost`                    | Hostname or IP where the user event UDP server should listen. Using a specific FQDN (e.g. `butler-sos.mycompany.net`) is recommended. |
| `udpServerConfig.portUserActivityEvents`        | Port on which the user event UDP server will listen. Should match the port in the log appender                                        |
| `udpServerConfig.messageQueue.maxConcurrent`    | Max number of messages being processed simultaneously (default: 10)                                                                            |
| `udpServerConfig.messageQueue.maxSize`            | Max queue size before messages are dropped (default: 200)                                                                              |
| `udpServerConfig.messageQueue.backpressureThreshold` | Warn when queue utilization reaches this % (default: 80)                                                                              |
| `udpServerConfig.rateLimit.enable`            | Enable rate limiting to prevent message flooding (default: false)                                                                        |
| `udpServerConfig.rateLimit.maxMessagesPerMinute` | Max messages per minute allowed (default: 600)                                                                               |
| `udpServerConfig.maxMessageSize`               | Max UDP message size in bytes (default: 65507, UDP max)                                                                              |
| `udpServerConfig.enableSourceValidation`       | Enable source IP validation for incoming UDP messages. When `true`, Butler SOS resolves `allowedSources` at startup and rejects non-matching sender IPs. If no sources are configured or resolved, validation is disabled at startup. Default: `false` |
| `udpServerConfig.allowedSources`               | List of allowed IPv4 addresses or hostnames. Hostnames are resolved to IPv4 at startup; unresolved entries are skipped. |
| `udpServerConfig.queueMetrics.influxdb.enable` | Store queue metrics in InfluxDB (default: false)                                                                              |
| `udpServerConfig.queueMetrics.influxdb.writeFrequency` | How often to write queue metrics in ms (default: 20000). 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `udpServerConfig.queueMetrics.influxdb.measurementName` | InfluxDB measurement name for queue metrics (default: user_events_queue)                                                  |
| `udpServerConfig.queueMetrics.influxdb.tags`     | Optional static tags for queue metrics                                                                                    |
| `tags`                                          | Array of tags (tagName/tagValue pairs) added to each user event before sending to InfluxDB                                            |
| `sendToMQTT.enable`                             | Should user events be sent to MQTT? `true`/`false`                                                                                    |
| `sendToMQTT.postTo.everythingTopic.enable`      | Should **all** user event messages be sent to an MQTT topic? `true`/`false`                                                           |
| `sendToMQTT.postTo.everythingTopic.topic`       | MQTT topic to which **all** user event messages will be sent                                                                          |
| `sendToMQTT.postTo.sessionStartTopic.enable`    | Should **session start** messages be sent to an MQTT topic? `true`/`false`                                                            |
| `sendToMQTT.postTo.sessionStartTopic.topic`     | MQTT topic for **session start** messages                                                                                             |
| `sendToMQTT.postTo.sessionStopTopic.enable`     | Should **session stop** messages be sent to an MQTT topic? `true`/`false`                                                             |
| `sendToMQTT.postTo.sessionStopTopic.topic`      | MQTT topic for **session stop** messages                                                                                              |
| `sendToMQTT.postTo.connectionOpenTopic.enable`  | Should **connection open** messages be sent to an MQTT topic? `true`/`false`                                                          |
| `sendToMQTT.postTo.connectionOpenTopic.topic`   | MQTT topic for **connection open** messages                                                                                           |
| `sendToMQTT.postTo.connectionCloseTopic.enable` | Should **connection close** messages be sent to an MQTT topic? `true`/`false`                                                         |
| `sendToMQTT.postTo.connectionCloseTopic.topic`  | MQTT topic for **connection close** messages                                                                                          |
| `sendToInfluxdb.enable`                         | Should user events be saved in InfluxDB? `true`/`false`                                                                               |
| `sendToNewRelic.enable`                         | Should user events be saved in New Relic? `true`/`false`                                                                              |
| `sendToNewRelic.destinationAccount`             | Array of New Relic account names to which user events will be sent                                                                    |
| `sendToNewRelic.scramble`                       | Should user directory and user ID fields be scrambled before sending to New Relic? `true`/`false`                                     |

---

### Butler-SOS.logEvents

Log events are used to capture Sense warnings, errors, and fatals in real time. Requires log appender XML file(s) to be added to Sense server(s).

Note that log events can be enabled/disabled per source (repository, proxy, scheduler, etc.).

Butler SOS uses an internal message queue to handle incoming log events. This ensures that a sudden burst of events doesn't overwhelm the server or the destination database.

| Parameter                                         | Description                                                                                                                          |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `udpServerConfig.serverHost`                      | Hostname or IP where the log event UDP server should listen. Using a specific FQDN (e.g. `butler-sos.mycompany.net`) is recommended. |
| `udpServerConfig.portLogEvents`                   | Port on which the log event UDP server will listen. Should match the port in the log appender                                        |
| `udpServerConfig.messageQueue.maxConcurrent`    | Max number of messages being processed simultaneously (default: 10)                                                                            |
| `udpServerConfig.messageQueue.maxSize`            | Max queue size before messages are dropped (default: 200)                                                                              |
| `udpServerConfig.messageQueue.backpressureThreshold` | Warn when queue utilization reaches this % (default: 80)                                                                              |
| `udpServerConfig.rateLimit.enable`            | Enable rate limiting to prevent message flooding (default: false)                                                                        |
| `udpServerConfig.rateLimit.maxMessagesPerMinute` | Max messages per minute allowed (default: 600)                                                                               |
| `udpServerConfig.maxMessageSize`               | Max UDP message size in bytes (default: 65507, UDP max)                                                                              |
| `udpServerConfig.enableSourceValidation`       | Enable source IP validation for incoming UDP messages. When `true`, Butler SOS resolves `allowedSources` at startup and rejects non-matching sender IPs. If no sources are configured or resolved, validation is disabled at startup. Default: `false` |
| `udpServerConfig.allowedSources`               | List of allowed IPv4 addresses or hostnames. Hostnames are resolved to IPv4 at startup; unresolved entries are skipped. |
| `udpServerConfig.queueMetrics.influxdb.enable` | Store queue metrics in InfluxDB (default: false)                                                                              |
| `udpServerConfig.queueMetrics.influxdb.writeFrequency` | How often to write queue metrics in ms (default: 20000). 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `udpServerConfig.queueMetrics.influxdb.measurementName` | InfluxDB measurement name for queue metrics (default: log_events_queue)                                                   |
| `udpServerConfig.queueMetrics.influxdb.tags`     | Optional static tags for queue metrics                                                                                    |
| `tags`                                            | Array of tags (tagName/tagValue pairs) added to each log event before sending to InfluxDB                                            |
| `source.engine.enable`                            | Should log events from the engine service be handled? `true`/`false`                                                                 |
| `source.proxy.enable`                             | Should log events from the proxy service be handled? `true`/`false`                                                                  |
| `source.repository.enable`                        | Should log events from the repository service be handled? `true`/`false`                                                             |
| `source.scheduler.enable`                         | Should log events from the scheduler service be handled? `true`/`false`                                                              |
| `source.qixPerf.enable`                         | Should log events relating to QIX performance be handled? `true`/`false`                                                              |
| `categorise.enable`                               | Should categorization of log events be enabled? `true`/`false`                                                                       |
| `categorise.rules`                                | Array of rules used to categorise log events                                                                                         |
| `categorise.rules[].description`                  | Description of the rule                                                                                                              |
| `categorise.rules[].logLevel[]`                   | Array of log levels to match against this rule                                                                                       |
| `categorise.rules[].action`                       | Action to take if matched. Values: `categorise`, `drop`                                                                              |
| `categorise.rules[].category[]`                   | Array of name-value pairs added to the log event if matched                                                                          |
| `categorise.rules[].filter[]`                     | Array of type-value pairs used to match log events                                                                                   |
| `categorise.rules[].filter[].type`                | Filter type. Values: `sw` (starts with), `ew` (ends with), `so` (substring of)                                                       |
| `categorise.rules[].filter[].value`               | The string value to match against the filter type                                                                                  |
| `categorise.ruleDefault`                          | Default values for categorization if no other rule matches                                                                           |
| `categorise.ruleDefault.enable`                   | Should the default rule be used? `true`/`false`                                                                                      |
| `categorise.ruleDefault.category[]`               | Array of name-value pairs added if no other rule matches                                                                             |
| `enginePerformanceMonitor.enable`                 | Should app performance data be extracted from log events? `true`/`false`                                                               |
| `enginePerformanceMonitor.appNameLookup.enable`   | Should app names be looked up based on app IDs? `true`/`false`                                                                         |
| `enginePerformanceMonitor.trackRejectedEvents.enable` | Should events rejected by the app performance monitor be tracked? `true`/`false`                                                   |
| `enginePerformanceMonitor.trackRejectedEvents.tags` | Tags added to rejected event data before storing in InfluxDB                                                                         |
| `enginePerformanceMonitor.monitorFilter.allApps.enable` | Should all apps be monitored? `true`/`false`                                                                                     |
| `enginePerformanceMonitor.monitorFilter.allApps.appExclude` | Array of apps to exclude from monitoring (by `appId` and/or `appName`)                                                       |
| `enginePerformanceMonitor.monitorFilter.allApps.objectType.allObjectTypes` | Should all object types be monitored? `true`/`false`                                                          |
| `enginePerformanceMonitor.monitorFilter.allApps.objectType.allObjectTypesExclude` | Array of object types to exclude when `allObjectTypes` is `true`                                         |
| `enginePerformanceMonitor.monitorFilter.allApps.objectType.someObjectTypesInclude` | Array of object types to include when `allObjectTypes` is `false`                                       |
| `enginePerformanceMonitor.monitorFilter.allApps.method.allMethods` | Should all methods be monitored? `true`/`false`                                                           |
| `enginePerformanceMonitor.monitorFilter.allApps.method.allMethodsExclude` | Array of methods to exclude when `allMethods` is `true`                                                  |
| `enginePerformanceMonitor.monitorFilter.allApps.method.someMethodsInclude` | Array of methods to include when `allMethods` is `false`                                                |
| `enginePerformanceMonitor.monitorFilter.appSpecific.enable` | Should app-specific monitoring be done? `true`/`false`                                                                       |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].include` | Array of apps to monitor (by `appId` and/or `appName`)                                                                    |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].objectType.allObjectTypes` | Should all object types be monitored for these apps? `true`/`false`                                   |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].objectType.allObjectTypesExclude` | Array of object types to exclude                                                                         |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].objectType.someObjectTypesInclude` | Array of object types to include                                                                        |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].appObject.allAppObjects` | Should all app objects be monitored? `true`/`false`                                                     |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].appObject.allAppObjectsExclude` | Array of app objects to exclude                                                                        |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].appObject.someAppObjectsInclude` | Array of app objects to include                                                                         |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].method.allMethods` | Should all methods be monitored? `true`/`false`                                                         |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].method.allMethodsExclude` | Array of methods to exclude                                                                            |
| `enginePerformanceMonitor.monitorFilter.appSpecific.app[].method.someMethodsInclude` | Array of methods to include                                                                           |
| `sendToMQTT.enable`                               | Should log events be sent to MQTT? `true`/`false`                                                                                    |
| `sendToMQTT.baseTopic`                            | Root MQTT topic for all log event messages                                                                                           |
| `sendToMQTT.postTo.baseTopic`                     | Should all log events be posted to the root topic? `true`/`false`                                                                    |
| `sendToMQTT.postTo.subsystemTopics`               | Should log events be posted to subsystem-specific topics? `true`/`false`                                                             |
| `sendToInfluxdb.enable`                           | Should log events be saved in InfluxDB? `true`/`false`                                                                               |
| `sendToNewRelic.enable`                           | Should log events be sent to New Relic? `true`/`false`                                                                               |
| `sendToNewRelic.destinationAccount`               | Array of New Relic account names to which log events will be sent                                                                    |
| `sendToNewRelic.source.engine.enable`             | Should log events from the engine service be handled?                                                                                |
| `sendToNewRelic.source.engine.logLevel.error`     | Should ERROR log events from the engine service be handled?                                                                          |
| `sendToNewRelic.source.engine.logLevel.warn`      | Should WARN log events from the engine service be handled?                                                                           |
| `sendToNewRelic.source.proxy.enable`              | Should log events from the proxy service be handled?                                                                                 |
| `sendToNewRelic.source.proxy.logLevel.error`      | Should ERROR log events from the proxy service be handled?                                                                           |
| `sendToNewRelic.source.proxy.logLevel.warn`       | Should WARN log events from the proxy service be handled?                                                                            |
| `sendToNewRelic.source.repository.enable`         | Should log events from the repository service be handled?                                                                            |
| `sendToNewRelic.source.repository.logLevel.error` | Should ERROR log events from the repository service be handled?                                                                      |
| `sendToNewRelic.source.repository.logLevel.warn`  | Should WARN log events from the repository service be handled?                                                                       |
| `sendToNewRelic.source.scheduler.enable`          | Should log events from the scheduler service be handled?                                                                             |
| `sendToNewRelic.source.scheduler.logLevel.error`  | Should ERROR log events from the scheduler service be handled?                                                                       |
| `sendToNewRelic.source.scheduler.logLevel.warn`   | Should WARN log events from the scheduler service be handled?                                                                        |

---

### Butler-SOS.cert

Certificates to use when connecting to Sense. Get these from the Certificate Export in QMC.

| Parameter              | Description                                                                    |
| ---------------------- | ------------------------------------------------------------------------------ |
| `clientCert`           | Certificate file. Exported from QMC                                            |
| `clientCertKey`        | Certificate key file. Exported from QMC                                        |
| `clientCertCA`         | Root certificate for above certificate files. Exported from QMC                |
| `clientCertPassphrase` | Password used to protect the certificate (as set when exporting cert from QMC) |

---

### Butler-SOS.mqttConfig

MQTT config parameters. These must be correctly defined for any other MQTT features in Butler SOS to work.

| Parameter    | Description                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `enable`     | Should health metrics be sent to MQTT? `true`/`false`                                                    |
| `brokerHost` | IP or FQDN of MQTT broker                                                                                |
| `brokerPort` | Broker port                                                                                              |
| `baseTopic`  | Default topic used if not otherwise specified elsewhere. Should end with `/`. For example: `butler-sos/` |

---

### Butler-SOS.newRelic

If enabled, select Butler SOS metrics and events will be sent to New Relic.

Note that New Relic destination accounts for events are defined in `Butler-SOS.userEvents` and `Butler-SOS.logEvents` sections, whereas destination accounts for metrics are defined in this section.

| Parameter                                          | Description                                                                                                                                  |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `enable`                                           | Should Qlik Sense health metrics be sent to New Relic? `true`/`false`                                                                        |
| `event.url`                                        | API URL for sending events to New Relic. Options: `https://insights-collector.eu01.nr-data.net` or `https://insights-collector.newrelic.com` |
| `event.header`                                     | Array of name/value pairs added as HTTP headers to all calls to New Relic event API                                                          |
| `event.attribute.static`                           | Array of name/value pairs representing attributes added to all events sent to New Relic                                                      |
| `event.attribute.dynamic.butlerSosVersion.enable`  | Should Butler SOS' version be attached as an attribute to events? `true`/`false`                                                             |
| `metric.destinationAccount`                        | Array of New Relic account names to which Sense health metrics will be sent                                                                  |
| `metric.url`                                       | API URL for sending metrics. Options: `https://insights-collector.eu01.nr-data.net/metric/v1` or `https://metric-api.newrelic.com/metric/v1` |
| `metric.header`                                    | Array of name/value pairs added as HTTP headers to all calls to New Relic metric API                                                         |
| `metric.dynamic.engine.memory.enable`              | Send Sense memory metrics to New Relic? `true`/`false`                                                                                       |
| `metric.dynamic.engine.cpu.enable`                 | Send Sense CPU metrics to New Relic? `true`/`false`                                                                                          |
| `metric.dynamic.engine.calls.enable`               | Send metrics about calls to the Sense engine? `true`/`false`                                                                                 |
| `metric.dynamic.engine.selections.enable`          | Send metrics about selections made in Sense apps? `true`/`false`                                                                             |
| `metric.dynamic.engine.sessions.enable`            | Send aggregated Sense engine session metrics? `true`/`false`                                                                                 |
| `metric.dynamic.engine.users.enable`               | Send aggregated Sense user metrics? `true`/`false`                                                                                           |
| `metric.dynamic.engine.saturated.enable`           | Send Sense engine saturation status? `true`/`false`                                                                                          |
| `metric.dynamic.apps.docCount.enable`              | Send metrics on loaded/active/in-memory Sense apps? `true`/`false`                                                                           |
| `metric.dynamic.apps.activeDocs.enable`            | Should data on active docs be sent to New Relic? `true`/`false`                                                                              |
| `metric.dynamic.apps.loadedDocs.enable`            | Should data on loaded docs be sent to New Relic? `true`/`false`                                                                              |
| `metric.dynamic.apps.inMemoryDocs.enable`          | Should data on in-memory docs be sent to New Relic? `true`/`false`                                                                           |
| `metric.dynamic.cache.cache.enable`                | Send Sense cache metrics to New Relic? `true`/`false`                                                                                        |
| `metric.dynamic.proxy.sessions.enable`             | Send aggregated Sense proxy metrics to New Relic? `true`/`false`                                                                             |
| `metric.attribute.static`                          | Array of name/value pairs representing attributes added to all Sense health metrics                                                          |
| `metric.attribute.dynamic.butlerSosVersion.enable` | Should Butler SOS' version be attached to Sense health metrics? `true`/`false`                                                               |

---

### Butler-SOS.prometheus

If enabled, select Butler SOS metrics will be exposed on a Prometheus compatible URL from where they can be scraped by Prometheus.

| Parameter | Description                                                                                                                                  |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `enable`  | Should health metrics be made available on a Prometheus compatible endpoint? `true`/`false`                                                  |
| `host`    | Hostname or IP on which the Prometheus endpoint should be available. Using a specific FQDN (e.g. `butler-sos.mycompany.net`) is recommended. |
| `port`    | Port on which the Prometheus endpoint will be available. Default 9842                                                                        |
| `nodeMetricsHost` | Optional. IP address the Node.js metrics endpoint listens on. Default `0.0.0.0`. Does not follow `host`. See [The Node.js metrics endpoint](/v15.0/getting-started/setup/prometheus#the-node-js-metrics-endpoint) |
| `nodeMetricsPort` | Optional. Port the Node.js metrics endpoint listens on. Default `9001` |

---

### Butler-SOS.influxdbConfig

InfluxDB config parameters. These must be correctly defined for any other InfluxDB features in Butler SOS to work.

| Parameter                           | Description                                                                                                                                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `enable`                            | Should health metrics be stored in InfluxDB? `true`/`false`                                                                                      |
| `host`                              | IP or FQDN of InfluxDB server                                                                                                                    |
| `port`                              | Port where InfluxDB server is listening. **NOTE:** Must be set to a value (e.g., 8086)                                                           |
| `version`                           | InfluxDB version. Valid values: `1`, `2` and `3`                                                                                                 |
| `maxBatchSize`                      | Maximum number of data points to write in a single batch. A whole number between 1 and 10000. If a batch fails, the failed points are written again in smaller batches, unless InfluxDB cannot be reached (default: 1000). See [`maxBatchSize` is defaulted and repaired](/v15.0/getting-started/setup/verify-config-file#maxbatchsize-is-defaulted-and-repaired) |
| `v3Config.database`                 | Database name for InfluxDB v3                                                                                                                    |
| `v3Config.description`              | Description of the InfluxDB database                                                                                                             |
| `v3Config.token`                    | Token for InfluxDB v3                                                                                                                            |
| `v3Config.retentionDuration`        | Retention duration for the InfluxDB database                                                                                                     |
| `v3Config.writeTimeout`             | Optional: Socket timeout in milliseconds (writing to InfluxDB) (default: 10000)                                                                  |
| `v3Config.queryTimeout`             | Optional: Query timeout in milliseconds (default: 60000)                                                                                         |
| `v2Config.org`                      | Organization name for InfluxDB v2                                                                                                                |
| `v2Config.bucket`                   | Bucket name for InfluxDB v2                                                                                                                      |
| `v2Config.description`              | Description of the InfluxDB bucket                                                                                                               |
| `v2Config.token`                    | Token for InfluxDB v2                                                                                                                            |
| `v2Config.retentionDuration`        | Retention duration for the InfluxDB bucket                                                                                                       |
| `v1Config.auth.enable`              | Enable if using a password-protected InfluxDB v1 database                                                                                        |
| `v1Config.auth.username`            | InfluxDB username                                                                                                                                |
| `v1Config.auth.password`            | InfluxDB password                                                                                                                                |
| `v1Config.dbName`                   | Name of InfluxDB v1 database to use                                                                                                              |
| `v1Config.retentionPolicy.name`     | Name of default retention policy created when database is first created                                                                          |
| `v1Config.retentionPolicy.duration` | Duration during which metrics are kept. See [InfluxDB docs](https://docs.influxdata.com/influxdb/v1.8/query_language/spec/#durations) for syntax |
| `includeFields.activeDocs`          | Should a list of currently active Sense apps be stored? `true`/`false`                                                                           |
| `includeFields.loadedDocs`          | Should a list of Sense apps opened in a user session be stored? `true`/`false`                                                                   |
| `includeFields.inMemoryDocs`        | Should a list of Sense apps loaded into memory be stored? `true`/`false`                                                                         |

---

### Butler-SOS.errorTracking

Track errors that occur when communicating with Qlik Sense servers or writing to destination systems (InfluxDB, MQTT, New Relic).

The `errorTracking.enable` setting is a **master switch** — when `false`, all error tracking is disabled (in-memory counting, summary logging, and InfluxDB writes).

| Parameter | Description |
|-----------|-------------|
| `enable` | Master switch for all error tracking. `true`/`false` |
| `logSummary.enable` | Log the running error totals to the console (at most once a minute while errors occur) and a final summary at midnight UTC. When `false`, no summary is logged. `true`/`false` |
| `influxdb.enable` | Write individual error events to InfluxDB. `true`/`false` |
| `influxdb.measurementName` | InfluxDB measurement name for error events (default: `butler_sos_errors`) |

---

### Butler-SOS.appNames

| Parameter              | Description                                                               |
| ---------------------- | ------------------------------------------------------------------------- |
| `enableAppNameExtract` | Should app names be extracted from Qlik Sense server? `true`/`false`      |
| `extractInterval`      | How often (milliseconds) should app names be extracted from Sense server? 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `hostIP`               | IP or FQDN of Sense server from which app names should be extracted       |

---

### Butler-SOS.userSessions

Extract user session data per virtual proxy.

| Parameter              | Description                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| `enableSessionExtract` | Should user session data be extracted? `true`/`false`              |
| `pollingInterval`      | How often (milliseconds) to poll for user session data. 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `excludeUser`          | Array of users (directory/userId pairs) that should be disregarded |

---

### Butler-SOS.serversToMonitor

| Parameter                               | Description                                                                                                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pollingInterval`                       | How often (milliseconds) to query the Sense healthcheck API. 1000 to 2147483647, see [Interval settings](#interval-settings) |
| `rejectUnauthorized`                    | Set to `false` to ignore warnings/errors caused by Qlik Sense's self-signed certificates. Set to `true` if the Qlik Sense root CA is available on the Butler SOS computer |
| `serverTagsDefinition`                  | List of tags to add to each server when storing data in InfluxDB. All tags defined here MUST be present in each server's definition section. May be left empty. See [Server tag checks](/v15.0/getting-started/setup/verify-config-file#server-tag-checks) |
| `servers`                               | Array of servers to monitor. For each server, a set of properties MUST be defined                                                                                         |
| `servers[].host`                        | FQDN of server. Domain should match that of the certificate exported from QMC. **NOTE:** Include the port (should be `:4747` unless changed from default)                 |
| `servers[].serverName`                  | Human friendly server name                                                                                                                                                |
| `servers[].serverDescription`           | Human friendly server description                                                                                                                                         |
| `servers[].userSessions.enable`         | Control whether user session data should be retrieved for this server                                                                                                     |
| `servers[].userSessions.host`           | Host and port from which to retrieve user session data. Usually `servername.mydomain.net:4243`                                                                            |
| `servers[].userSessions.virtualProxies` | An array of objects specifying which virtual proxies on this server to retrieve user session data from. Each object has a `virtualProxy` property (e.g. `/`, `/hdr`, `/sales`) |
| `servers[].serverTags`                  | A list of key-value pairs providing metadata for servers. Can be used in Grafana dashboards. Every tag must have a value; `false`, `0` and an empty string are values, a tag with nothing after the colon is not |
| `servers[].headers`                     | A list of key-value pairs. Headers specified here will be used when retrieving metrics from this Sense server                                                             |
