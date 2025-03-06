# REFERENCES

[Learning OpenTelemetry: Setting Up and Operating a Modern Observability System](https://www.amazon.com/Learning-OpenTelemetry-Setting-Operating-Observability/dp/1098147189)

# INTRODUCTION

The Astronomy Shop is intended to allow developers, operators, and other end
users the ability to explore a “production-lite” deployment of a project.
To create a useful demo with interesting observability examples, some things were
included that you wouldn’t necessarily see in a “real” production application,
such as code designed to simulate failures.

![Application setup](images/infra.png)

We can break the overall architecture down into two basic parts: **observability
concerns** and **application concerns**. 

**Observability Concerns**: Observability concerns are responsible for some part of the overall observability of the application—by collecting and transforming telemetry data, storing and querying it, or visualizing those queries. These concerns include the load generator, the OpenTelemetry Collector, Grafana, Prometheus, Jaeger, and OpenSearch. The load generator is also an observability concern, since it puts a consistent amount of load on the demo application to simulate what a “real-world” environment might look like.

**Application concerns**: The application concerns are the services that handle business logic and functional requirements, such as the email service (which handles sending transactional emails to customers) and the currency service (which is responsible for converting between all supported currency values in the application).
