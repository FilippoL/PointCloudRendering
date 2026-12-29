> This is an unmodified fork of [AlfonsoLRz/PointCloudRendering](https://github.com/AlfonsoLRz/PointCloudRendering) by Alfonso López. All the work described below is theirs; see [LICENSE](LICENSE). Upstream was last updated in March 2022.

# Large Point Cloud Rendering
This project is intended for fast rendering of large point clouds in OpenGL through compute shaders, providing an interface for visualizing them with a high rate of frames per second (FPS). This work is mainly based on the research of Markus Schütz, though further operations are here enabled.

<p align="center">
  <img src="Assets/Images/AbstractComposition.png" width="800px" alt="PointCloudRenderingIntro">
</p>

___
## Features

* The provided project opens large point clouds limited by the memory size of the GPU. The maximum allowed size of a Shader Storage Buffer Objects (SSBO) is far behind the GPU capabilities, thus the point clouds are partitioned into several chunks. Nevertheless, point clouds of several GBs may not be rendered in this application.

* Beyond opening large point clouds, the proposed work mentioned in the references allows us to improve the visualization of a point cloud through the last extensions of compute shaders. See the image below to compare the enhancement with respect to GL_POINTS rendering mode.

<p align="center">
  <img src="Assets/Images/HQRComparison.png" width="800px" alt="HQRComparison">
</p>

* As an alternative for large point clouds that cannot be completely loaded into the GPU, we provide a tool for reducing the size of a point cloud. For that purpose, points are sorted along a _z_-curve to compress neighbourhoods into a single point.

<p align="center">
  <img src="Assets/Images/ReductionComparison.png" width="800px" alt="ReductionComparison">
</p>

* Take screenshots of higher dimensions than the current canvas size. By default, they are saved as Screenshot.png under the root directory, though both the size multiplier and path destination are customizable.

* Graphical User Interface (GUI) provided by the ImGui library with the aim of configuring the visualization of the environment as well as the loading stage.

<p align="center">
  <img src="Assets/Images/GUI.png" width="800px" alt="GUI">
</p>

___
## TODO

* Include a more refined reduction algorithm, as the neighbourhood reduction given by Morton codes is mainly driven by the precision of such values for representing close points.

* Translate code to Vulkan, as it might severely improve the performance.

___
### Dependencies

`imgui: 1.82`
`glm: 0.9.9`
`glew`
`glfw: 3.3.0`
`openGL: ≥ 4.5`

To build, open `PointCloudRendering.sln` in Visual Studio (not verified).

___
### References

> Markus Schütz and Bernhard Kerbl and Michael Wimmer. 2021. **Rendering Point Clouds with Compute Shaders and Vertex Order Optimization**. [arXiv:2104.07526](https://arxiv.org/abs/2104.07526)

> Markus Schutz and Michael Wimmer. 2019. **Rendering Point Clouds with Compute Shaders**. In SIGGRAPH Asia 2019 Posters (SA '19). Association for Computing Machinery, New York, NY, USA, Article 32, 1–2. DOI: https://doi.org/10.1145/3355056.3364554
