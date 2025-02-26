[Doc ref](https://www.science.org/doi/10.1126/scirobotics.abm6074), 

### INTRODUCTION

For ROS1 Every effort was made to create a quality and performant system, but security, network topology, and system up-time were not prioritized. Regardless, ROS 1 has become influential in nearly every intelligent machine sector. Its commercial rise was the result of flagship projects providing autonomous navigation, simulation, visualization, control, and more.

ROS 2, was redesigned from the ground up to address these challenges while building on the success of its community-driven capabilities ROS 2 is based on the Data Distribution Service (DDS), an open standard for communications that is used in critical infrastructure such as military, spacecraft, and financial systems 

![image](https://github.com/user-attachments/assets/74b2af35-7a4a-4a0f-977f-de5aa706c92c)

The ROS 1 community attempted to address some of these concerns, but in nearly all cases, there were compromises made because of architectural and engineering limitations. For example, to address the single point of failure (“rosmaster”), it was required to patch all of the existing client libraries individually with bespoke solutions. In other cases, it was possible to extend ROS 1 for security, via the SROS project. Although successful, it was difficult to maintain and needed further development to meet security trends. These are just two of the many attempts to patch ROS 1, which extended its useful lifetime but did not solve its core limitations.
