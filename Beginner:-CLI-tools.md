
# Topics

The most common pattern that users will interact with is topics, which are an asynchronous message-passing framework. ROS 2 provides the same publish-subscribe functionality but focuses on using asynchronous messaging to organize a system using strongly typed interfaces. It does so by organizing end points in a computational graph under the concept of a node. The node is an important organizational unit that allows a user to reason about a complex system, 

The anonymous publish-subscribe architecture allows many-to-many communication, which is advantageous for system introspection. A developer may observe any messages passing on a topic by creating a subscription to that topic without any changes.

![scirobotics abm6074-f1](https://github.com/user-attachments/assets/126bd416-9db2-4657-8f97-8f558c01de81)

# Services

Asynchronous communication is not always the right tool. ROS 2 also provides a request-response style pattern, known as services. Request-response communication provides easy data association between a request and response pair, which can be useful when ensuring a task was completed or received. Uniquely, ROS 2 allows a service client’s process to not be blocked during a call. Services are also organized under a node for organization and introspection, allowing a subsystem’s interfaces to appear together in system diagnostics.

# Architectural node patterns

There are additional architectural patterns to help developers structure their programs. ROS 2 provides a pattern for managing the lifecycle of nodes that transition through a **state machine with states like unconfigured, inactive, active, and finalized**. These states allow system integrators to control when certain nodes are active. This is an important tool for coordinating various parts of the distributed asynchronous system.

As previously discussed in the last section, communications are agnostic to the location of end points within machines and processes. However, in which machine or process to put each node is not something that should be decided when writing the node but instead depends on how the node is used in the larger system. Nodes that are written as components can be allocated to any process as a configuration. This is an important feature for systems under development, allowing the developer to rearrange where nodes are running based on a variety of circumstances. For example, multiple nodes might be configured to share a process to conserve system resources or reduce latency.