This page would be elaborated in Chinese. For original post please ref to [this](https://learnopengl.com/#!PBR/Theory)

## PBR的好处
* 更真实
* 美术能根据物理参数来制作材质并且保证在不同光照下的一致性，减少调整材质参数的工作

## PBR光照模型至少要满足
* 基于微表面模型(Microfacet surface model)
* 能量守恒
* 使用基于物理的BRDF函数

## 反射方程
<img src="http://www.sciweavers.org/tex2img.php?eq=L_o%28p%2C%5Comega_o%29%20%3D%20%5Cint%5Climits_%7B%5COmega%7D%20f_r%28p%2C%5Comega_i%2C%5Comega_o%29%20L_i%28p%2C%5Comega_i%29%20n%20%5Ccdot%20%5Comega_i%20%20d%5Comega_i&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0" align="center" border="0" alt="L_o(p,\omega_o) = \int\limits_{\Omega} f_r(p,\omega_i,\omega_o) L_i(p,\omega_i) n \cdot \omega_i  d\omega_i" width="349" height="58" />