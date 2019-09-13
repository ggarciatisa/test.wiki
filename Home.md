  
![](https://lh3.googleusercontent.com/_wAEzUNKnj3DKNeotfUjSdKpXkgQeP7pOBEy1v4HB9-r_Rt63Ld_eJJ4VbWsqLinnQB4kE5F2USg=s1000 "banner")
  
|[Home](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Home )|[Install](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Installation%20instructions )|[Configuration](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Configuration )|[Calibration](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Calibration )|[CAD Model](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/CAD%20Model )|[Segmentation 3D](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Segmentation%203D )|[Segmentation Foreground 3D](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Segmentation%20Foreground%203D )|
  
#  Segmentation 3D {#segmentation-3d }
  
  
##  Geometric Camera Model {#geometric-camera-model }
The geometric model of the camera is based on the pinhole model
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}=&#x5C;begin{bmatrix}f_x%20&amp;0&amp;c_x&#x5C;&#x5C;0&amp;f_y&amp;c_y&#x5C;&#x5C;0&amp;0&amp;1&#x5C;end{bmatrix}&#x5C;begin{bmatrix}r_{11}%20&amp;r_{12}&amp;r_{13}&amp;t_{1}&#x5C;&#x5C;r_{21}%20&amp;r_{22}&amp;r_{23}&amp;t_{2}&#x5C;&#x5C;r_{31}%20&amp;r_{32}&amp;r_{33}&amp;t_{3}&#x5C;end{bmatrix}&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;&#x5C;Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
where <img src="https://latex.codecogs.com/png.latex?&#x5C;lbrack%20X,%20Y,Z,1&#x5C;rbrack%20^&#x5C;top"/> are the absolute coordinates of a given point in space and <img src="https://latex.codecogs.com/png.latex?&#x5C;lbrack%20u,v&#x5C;rbrack%20^&#x5C;top"/> are the corresponding coordinates in the image space. Each parameter is obtained using OpenCV camera calibration algorithms and a calibration rig.
![pinhole](rsrc/segmentation/pinhole.jpg#center "Pinhole Camera Model")
  
The previous expression can be rewritten as
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda%20&#x5C;vec{x}_{&#x5C;text{view}}%20=%20P_{&#x5C;text{view}}S_{&#x5C;text{view}}&#x5C;vec{X}"/></p>  
  
where <img src="https://latex.codecogs.com/png.latex?&#x5C;text{view}%20=%20&#x5C;{&#x5C;text{top},&#x5C;text{left},&#x5C;text{right}&#x5C;}"/>. Grouping <img src="https://latex.codecogs.com/png.latex?P"/> and <img src="https://latex.codecogs.com/png.latex?S"/> in a single matrix <img src="https://latex.codecogs.com/png.latex?M"/>, the camera model can be rewritten as
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda%20&#x5C;vec{x}_{&#x5C;text{view}}%20=%20M_{&#x5C;text{view}}&#x5C;vec{X}"/></p>  
  
  
##  Solving a 3D point from a known Z {#solving-a-3d-point-from-a-known-z }
The camera model does not allow solving for <img src="https://latex.codecogs.com/png.latex?&#x5C;begin{bmatrix}X&amp;Y&amp;Z&#x5C;end{bmatrix}^T"/> since the right hand matrix are not square hence the system is underdetermined.
If the height of the object is known (i.e. the moulding width) the problem can be expressed as:
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda%20&#x5C;vec{x}_{&#x5C;text{view}}%20=&#x5C;begin{bmatrix}m_{11}%20&amp;m_{12}&amp;m_{13}&amp;m_{14}&#x5C;&#x5C;m_{21}%20&amp;m_{22}&amp;m_{23}&amp;m_{24}&#x5C;&#x5C;m_{31}%20&amp;m_{32}&amp;m_{33}&amp;m_{34}&#x5C;end{bmatrix}&#x5C;vec{X}"/></p>  
  
  
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}=&#x5C;begin{bmatrix}m_{11}%20&amp;m_{12}&#x5C;&#x5C;m_{21}%20&amp;m_{22}&#x5C;&#x5C;m_{31}%20&amp;m_{32}&#x5C;end{bmatrix}&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;end{bmatrix}+&#x5C;begin{bmatrix}m_{13}%20&amp;m_{14}&#x5C;&#x5C;m_{23}%20&amp;m_{24}&#x5C;&#x5C;m_{33}%20&amp;m_{34}&#x5C;end{bmatrix}&#x5C;begin{bmatrix}Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
defining <img src="https://latex.codecogs.com/png.latex?M_1"/> y <img src="https://latex.codecogs.com/png.latex?M_2"/>
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}=M_1&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;end{bmatrix}+M_2&#x5C;begin{bmatrix}Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
grouping
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}-M_1&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;end{bmatrix}=M_2&#x5C;begin{bmatrix}Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
rewriting
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;begin{bmatrix}&#x5C;begin{array}{c:c}-M_1&amp;&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}&#x5C;end{array}&#x5C;end{bmatrix}&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;&#x5C;&#x5C;lambda&#x5C;end{bmatrix}=M_2&#x5C;begin{bmatrix}Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
then
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;&#x5C;&#x5C;lambda&#x5C;end{bmatrix}=&#x5C;begin{bmatrix}&#x5C;begin{array}{c:c}-M_1&amp;&#x5C;begin{bmatrix}u&#x5C;&#x5C;v&#x5C;&#x5C;1&#x5C;end{bmatrix}&#x5C;end{array}&#x5C;end{bmatrix}^{-1}M_2&#x5C;begin{bmatrix}Z&#x5C;&#x5C;1&#x5C;end{bmatrix}"/></p>  
  
finally the point is given by
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}%20=%20&#x5C;begin{bmatrix}X&#x5C;&#x5C;Y&#x5C;&#x5C;Z&#x5C;end{bmatrix}"/></p>  
  
##  Solving a 3D moulding {#solving-a-3d-moulding }
  
 1. Undistort top view
 2. Segmentate using [Profile Foreground Mask](https://bitbucket.org/idtecnologiaintegral/molduras_mca/wiki/Segmentation%20Foreground%203D ) and intensity threshold.
 2. From top view image segmentation find the 2D line that lies on top of the left, right, front and back edges of the moulding.
 3. Using the moulding profile loaded in SVG (scalable vector graphic), determine the moulding height <img src="https://latex.codecogs.com/png.latex?Z_L"/> and <img src="https://latex.codecogs.com/png.latex?Z_R"/> of the corresponding edge.
 4. For each point in the 2D line, assuming a constant height (<img src="https://latex.codecogs.com/png.latex?Z_L"/> or <img src="https://latex.codecogs.com/png.latex?Z_R"/>), solve each 3D point that lies in the left and right edges of the moulding <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{i,&#x5C;text{left}}"/> and <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{i,&#x5C;text{right}}"/>.
 7. Fit parameters <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{d}_{&#x5C;text{left}}"/>,<img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{&#x5C;text{left},0}"/> <img src="https://latex.codecogs.com/png.latex?&#x5C;in&#x5C;reals^3"/> of the line
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{&#x5C;text{left}}(t)%20=%20t&#x5C;vec{d}_{&#x5C;text{left}}+&#x5C;vec{X}_{&#x5C;text{left},0}"/></p>  
  
and <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{d}_{&#x5C;text{right}}"/>,<img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{&#x5C;text{right},0}"/> <img src="https://latex.codecogs.com/png.latex?&#x5C;in&#x5C;reals^3"/> of the line
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{&#x5C;text{right}}(t)%20=%20t&#x5C;vec{d}_{&#x5C;text{right}}+&#x5C;vec{X}_{&#x5C;text{right},0}"/></p>  
  
Both lines must have the same direction <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{d}%20=%20&#x5C;vec{d}_{&#x5C;text{right}}%20=%20&#x5C;vec{d}_{&#x5C;text{left}}"/>
7. Fit a 3D planes for front and back planes of the moulding
<p align="center"><img src="https://latex.codecogs.com/png.latex?p_F:%20&#x5C;vec{n_&#x5C;text{front}}(&#x5C;vec{X}-&#x5C;vec{X}_{&#x5C;text{front},0})%20=0"/></p>  
  
<p align="center"><img src="https://latex.codecogs.com/png.latex?p_B:%20&#x5C;vec{n_&#x5C;text{back}}(&#x5C;vec{X}-&#x5C;vec{X}_{&#x5C;text{back},0})%20=0"/></p>  
  
Both planes should have the same normal directions <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{n}%20=%20&#x5C;vec{n_&#x5C;text{front}}%20=%20&#x5C;vec{n_&#x5C;text{back}}"/> and paralell to <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{d}"/>.
8. For each curve in the CAD file, calculate a 3D lines <img src="https://latex.codecogs.com/png.latex?l_{L,i}"/> that correspond to each <img src="https://latex.codecogs.com/png.latex?x_1"/> of the respective curve and <img src="https://latex.codecogs.com/png.latex?l_{R,i}"/> that correspond to <img src="https://latex.codecogs.com/png.latex?x_4"/>.
  
9. For each curve in the CAD file, intersect <img src="https://latex.codecogs.com/png.latex?l_{R,i}"/> and <img src="https://latex.codecogs.com/png.latex?l_{L,i}"/> with <img src="https://latex.codecogs.com/png.latex?p_F"/> and <img src="https://latex.codecogs.com/png.latex?p_B"/> and store <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{FR,i}"/>, <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{BR,i}"/>, <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{FL,i}"/>, <img src="https://latex.codecogs.com/png.latex?&#x5C;vec{X}_{BL,i}"/>.
  
##  Segmentation of each view {#segmentation-of-each-view }
  
 1. Undistort view
 2. For each visible curve of the CAD file, calulate
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda_{FR,i}&#x5C;vec{x}_{FR,i}=M_{&#x5C;text{view}}&#x5C;vec{X}_{FR,i}"/></p>  
  
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda_{FR,i}&#x5C;vec{x}_{BR,i}=M_{&#x5C;text{view}}&#x5C;vec{X}_{BR,i}"/></p>  
  
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda_{FR,i}&#x5C;vec{x}_{FL,i}=M_{&#x5C;text{view}}&#x5C;vec{X}_{FL,i}"/></p>  
  
<p align="center"><img src="https://latex.codecogs.com/png.latex?&#x5C;lambda_{FR,i}&#x5C;vec{x}_{BL,i}=M_{&#x5C;text{view}}&#x5C;vec{X}_{BL,i}"/></p>  
  
 3. Process each zone independently.
  