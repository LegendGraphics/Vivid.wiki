This page would be elaborated in Chinese. For original post please ref to [this](https://learnopengl.com/#!PBR/Theory)

## PBR的好处
* 更真实
* 美术能根据物理参数来制作材质并且保证在不同光照下的一致性，减少调整材质参数的工作

## PBR光照模型至少要满足
* 基于微表面模型(Microfacet surface model)
* 能量守恒
* 使用基于物理的BRDF函数

## 反射方程
L_o(p,\omega_o) = \int\limits_{\Omega} f_r(p,\omega_i,\omega_o) L_i(p,\omega_i) n \cdot \omega_i  d\omega_i