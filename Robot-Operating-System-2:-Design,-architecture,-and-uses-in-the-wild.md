[Doc ref](https://www.science.org/doi/10.1126/scirobotics.abm6074), 

### INTRODUCTION

For ROS1 Every effort was made to create a quality and performant system, but security, network topology, and system up-time were not prioritized. Regardless, ROS 1 has become influential in nearly every intelligent machine sector. Its commercial rise was the result of flagship projects providing autonomous navigation, simulation, visualization, control, and more.

ROS 2, was redesigned from the ground up to address these challenges while building on the success of its community-driven capabilities ROS 2 is based on the Data Distribution Service (DDS), an open standard for communications that is used in critical infrastructure such as military, spacecraft, and financial systems 

![image](https://github.com/user-attachments/assets/74b2af35-7a4a-4a0f-977f-de5aa706c92c)

The ROS 1 community attempted to address some of these concerns, but in nearly all cases, there were compromises made because of architectural and engineering limitations. For example, to address the single point of failure (“rosmaster”), it was required to patch all of the existing client libraries individually with bespoke solutions. In other cases, it was possible to extend ROS 1 for security, via the SROS project. Although successful, it was difficult to maintain and needed further development to meet security trends. These are just two of the many attempts to patch ROS 1, which extended its useful lifetime but did not solve its core limitations.

# Topics

The most common pattern that users will interact with is topics, which are an asynchronous message-passing framework. ROS 2 provides the same publish-subscribe functionality but focuses on using asynchronous messaging to organize a system using strongly typed interfaces. It does so by organizing end points in a computational graph under the concept of a node. The node is an important organizational unit that allows a user to reason about a complex system, 

The anonymous publish-subscribe architecture allows many-to-many communication, which is advantageous for system introspection. A developer may observe any messages passing on a topic by creating a subscription to that topic without any changes.

![scirobotics abm6074-f1](https://github.com/user-attachments/assets/126bd416-9db2-4657-8f97-8f558c01de81)

# Services

Asynchronous communication is not always the right tool. ROS 2 also provides a request-response style pattern, known as services. Request-response communication provides easy data association between a request and response pair, which can be useful when ensuring a task was completed or received. Uniquely, ROS 2 allows a service client’s process to not be blocked during a call. Services are also organized under a node for organization and introspection, allowing a subsystem’s interfaces to appear together in system diagnostics.

# Architectural node patterns

There are additional architectural patterns to help developers structure their programs. ROS 2 provides a pattern for managing the lifecycle of nodes that transition through a **state machine with states like unconfigured, inactive, active, and finalized**. These states allow system integrators to control when certain nodes are active. This is an important tool for coordinating various parts of the distributed asynchronous system.

As previously discussed in the last section, communications are agnostic to the location of end points within machines and processes. However, in which machine or process to put each node is not something that should be decided when writing the node but instead depends on how the node is used in the larger system. Nodes that are written as components can be allocated to any process as a configuration. This is an important feature for systems under development, allowing the developer to rearrange where nodes are running based on a variety of circumstances. For example, multiple nodes might be configured to share a process to conserve system resources or reduce latency.

## [A little about package.xml files](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html#id4)

The package.xml is the file in your software where rosdep finds the set of dependencies. It is important that the list of dependencies in the package.xml is complete and correct, which allows all of the tooling to determine the packages dependencies. Missing or incorrect dependencies can lead to users not being able to use your package, to packages in a workspace being built out-of-order, and to packages not being able to be released.

The dependencies in the package.xml file are generally referred to as “rosdep keys”. These dependencies are manually populated in the package.xml file by the package’s creators and should be an exhaustive list of any non-builtin libraries and packages it requires.

These are represented in the following tags (see [REP-149](https://ros.org/reps/rep-0149.html) for the full specification):

[rosdep operation](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html#rosdep-operation)
```
rosdep install --from-paths src -y --ignore-src
```