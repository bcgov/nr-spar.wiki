Observability is related the extent to which you can understand the internal state or condition of a complex system based only on knowledge of its external outputs.(1) With that, we're working to add observability features to SPAR, and send logs to OpenSearch.

In order to have a fully working system, you'll need to:

- Have your application logging to a file in the ECS Format (Elastic Common Schema), to make it easier to be parsed;
- Have your application logs accessible on OpenShift. (In this page you'll find how to deploy on a PVC);
- A running instance of FluentBit. (In this page you'll find how to deploy with an existing DeploymentConfig);
- Create a FluentBit configuration file. (For that, you may need to learn more FluentBit itself);

OpenSearch SPAR Dashboard can be found here: [SPAR OpenSearch Dashboard](https://apm.io.nrs.gov.bc.ca/_dashboards/goto/83dd3f1b6ace85a086c43221b61d71a7?security_tenant=FSA_Modernization_Program)

Below you can find all required steps to get your Spring Boot application ready. Note that these steps cover how we did for SPAR, so that's one way of getting it done.

## Dependencies

No extra dependency is required. Spring Boot dependencies already includes all logging systems and Logback. But in case your project is different, you can add it to your dependency tree.

## Logback configurations

You need to create a file called **logback-spring.xml** in the **resources** folder. The content can be different due to project needs.

Note that:

- Some environment variables are being created in the top of the file, like `serviceEnv`, `applicationName`, and others;
- There's a **springProfile** tag that enables logging to file only for **production**;
- Spring Boot provides logging options and pattern settings out of the box right in the applications properties (or yaml) file. Feel free to go with a separate file or modify the properties one;
- Pay extra attention to the pattern of your JSON log file;

### logback-spring.xml file for SPAR backend

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
 <property name="LOGS" value="/logs" />
 <springProperty scope="context" name="serviceEnv" source="nr-spar-env" />
 <springProperty scope="context" name="applicationName" source="spring.application.name" />
 <springProperty scope="context" name="sparTeamEmail" source="nr-spar-team-email-address" />
 <springProperty scope="context" name="ecsVersion" source="nr-spar-ecs-version" />

 <appender name="Console" class="ch.qos.logback.core.ConsoleAppender">
   <!-- https://logback.qos.ch/manual/layouts.html -->
   <!-- %d = 2006-10-20 14:06:49,812 or we can use like %date{HH:mm:ss.SSS}, or %d{ISO8601} -->
   <!-- %p = level -->   <!-- %C{length} = fully qualified class name of the caller -->
   <!-- %t = thread name -->   <!-- %m = message -->   <!-- %n = new line -->
   <layout class="ch.qos.logback.classic.PatternLayout">
     <Pattern>
       %date{HH:mm:ss.SSS} %highlight(%-5level) [%blue(%t)] %yellow(%C): %msg%n%throwable
     </Pattern>
   </layout>
 </appender>

 <appender name="RollingFile" class="ch.qos.logback.core.rolling.RollingFileAppender">
   <file>${LOGS}/postgres-api.log</file>
   <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
     <Pattern>{"labels.project":"${applicationName}","service.environment":"${serviceEnv}","@timestamp":"%date{yyyy-MM-dd HH:mm:ss.SSS}","log.level":"%p","log.logger":"%logger{36}","message":"%m","ecs.version":"${ecsVersion}","event.category":"web","event.dataset":"application.log.utc","event.ingested":"diagnostic","event.kind":"event","organization.id":"${sparTeamEmail}","organization.name":"SPAR Team"}%n</Pattern>
   </encoder>
   <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
     <!-- rollover daily and when the file reaches 10 MegaBytes -->
     <fileNamePattern>${LOGS}/archived/postgres-api-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
     <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
       <maxFileSize>10MB</maxFileSize>
     </timeBasedFileNamingAndTriggeringPolicy>
   </rollingPolicy>
 </appender>

 <springProfile name="!prod">
   <!-- LOG everything at INFO level -->
   <root level="info">
     <appender-ref ref="Console" />
   </root>
   <!-- LOG "ca.bc.gov.backendstartapi*" at TRACE level -->
   <logger name="ca.bc.gov.backendstartapi" level="trace" additivity="false">
     <appender-ref ref="Console" />
   </logger>
 </springProfile>

 <springProfile name="prod">
   <!-- LOG everything at INFO level -->
   <root level="info">
     <appender-ref ref="RollingFile" />
     <appender-ref ref="Console" />
   </root>
   <!-- LOG "ca.bc.gov.backendstartapi*" at TRACE level -->
   <logger name="ca.bc.gov.backendstartapi" level="trace" additivity="false">
     <appender-ref ref="RollingFile" />
     <appender-ref ref="Console" />
   </logger> </springProfile>
 </configuration>
```

## ECS configurations - Elastic Common Schema

The logging pattern should be in place accordingly to ECS. And also should attend some especific configurations, those are:

- `labels.project`: your can use the service name here. For SPAR we have: spar-postgres-api
- `service.environment`: do not use contractions, like dev. It should be development.
- `thread`: not included in the application generic index (according to One Team). This is a default option for Java logs, but you can remove, because it will not be parsed.
- `ecs.version`: 8.8
- `event.category`: web
- `event.dataset`: application.log.utc
- `organization.id`: team mail
- `organization.name`: team name

If you want to understand more about ECS, take a look on these links:

- [Commong Log Format on Wikipedia](https://en.wikipedia.org/wiki/Common_Log_Format)
- [Common Schema on Confluence](https://apps.nrs.gov.bc.ca/int/confluence/display/1TEAM/Common+Schema)

## Fluent Bit Configurations and Funbucks

Your applications needs to have its own FluentBit configuration. This is done using **Funbucks**. Funbucks enables you to configure your applications's input, parser, filter and outputs. Through Funbucks you can put your configuration in place, and using its command line instructions you can generate final files that can be used, including files for OpenShift.

At the time of this writing, Funbucks doesn't provide a template, so you need to copy an existing application and modify according to your application needs.

Key notes for Funbucks:

- You need to log your application's message using single quote, otherwise parsing issues will be faced;
- In case you're sending the timestamp in UTC, update your `event.dataset` to `application.log.utc`;
- The `typeTag` variable comes from `config/server/app_spar.json` (where app_spar.json is the file created for SPAR). In this file look the key `apps.id`;
- You'll need an input file path, where the log will come from. This should be defined in the file `config/templates/app_spar_postgres/app_spar_postgres.json` (where app_spar_postgres is the name created for SPAR). In this file look for the key `context.inputFile`;
  - Note that the variable name inside `context` may change. You can name it as you wish, but make sure to reference the same name in the `input/inputs.conf.njk` file.
- Make sure to double check the filters.conf.njk file. Here is where some tags will be added or handled. There are required items:
  - `Add service.name spar_postgres_api`
  - `Add service.type postgres_api`
- Also on this same file (filters), feel free to remove tags that are being sent by your application logs, like these:
  - `Add event.category web`
  - `Add event.kind event`

### Getting started with Fluent Bit

- What it is: https://docs.fluentbit.io/manual/about/what-is-fluent-bit
- Key concepts: https://docs.fluentbit.io/manual/concepts/key-concepts
- Inputs: https://docs.fluentbit.io/manual/pipeline/inputs
- Parsers: https://docs.fluentbit.io/manual/pipeline/parsers
- Filters: https://docs.fluentbit.io/manual/pipeline/filters
- Outputs: https://docs.fluentbit.io/manual/pipeline/outputs

You can learn more about Funbuck on its repository, here: https://github.com/bcgov-nr/nr-funbucks

### FluentBit Config files for SPAR

- File **config/server/app_spar.json**
```json
{
  "address": "",
  "proxy": "",
  "logsProxyDisabled": "true",
  "os": "openshift",
  "apps": [
    {
      "id": "spar",
      "type": "app_spar_postgres",
      "context": {
        "environment": "production"
      }
    }
  ],
  "context": {
    "fluentLogFileEnabled": false
  },
  "oc": {
    "configmap": {
      "metadata": {
        "name": "spar-config",
        "labels": {
          "app": "nr-spar-backend"
        }
      },
      "prefix": "{{- if .Values.fluentbit.enable -}}\n",
      "suffix": "\n{{- end -}}"
    },
    "volume": {
      "indent": 6
    }
  }
}
```