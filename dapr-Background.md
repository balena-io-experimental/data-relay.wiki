[dapr](https://dapr.io/) makes it easy to develop an application with an array of supporting services that likely exist on other platforms. Its focus is application centric, and aims to abstract away the implementation of the other services. For example, dapr supports the Pub/Sub implementations on Azure, AWS, and GCP. So the application interface to push messages is the same across all of the Pub/Sub providers. 

An application uses simple, standardized gRPC/HTTP messages/requests to push (egress) and pull (ingress) of application data via dapr. dapr provides a *sidecar* that manages the details of interacting with the service implementation. 

This sidecar mechanism is generically useful. In fact it may allow us to provide a standard communication interface between balena blocks. For example, there may be various implementations of a video stream analyzer. If so, we could create dapr bindings for the analyzer implementations, and an application container need only ask generically for video processing, with the dapr bindings handling the details. This capability reduces that friction for the application builder.

# References

dapr is an example implementation of the [Open Application Model](https://oam.dev/), which defines an application centric model for cloud (or edge in our case) applications. See ThoughtWorks [assessment](https://www.thoughtworks.com/radar/techniques/open-application-model-oam) of OAM.

[Learning Dapr](https://www.oreilly.com/library/view/learning-dapr/9781492072416/) is a book from O'Reilly written by two of the developers of dapr.

# Related Implementations

Hashicorp [Waypoint](https://www.waypointproject.io) is more focused on providing a consistent build-deploy-release flow across deployment platforms like EC2, GCP, or Kubernetes.

[KubeVela](https://kubevela.io) aims to hide Kubernetes configuration from the application developer. The OAM web site points to it as an example implementation.

