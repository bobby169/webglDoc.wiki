# 光照
掌握光照的技巧是很重要的。在正确的光照效果下，三维场景会更逼真，而缺了光照，它就会显得单调和枯燥。

## 光照原理
现实世界中的物体被光线照射时，会反射一部分光。只有当反射光线进入你的眼睛时，你才能够看到物体并辨认出它的颜色。比如，白色的盒子会反射白光，当白光进入你的眼睛时，你才能看到盒子是白色的。

在现实世界中，当光线照射到物体上时，发生了两个重要的现象：
- 根据光源和光线方向，物体不同表面的明暗程度变得不一致
- 根据光源和光线方向，物体向地面投下了影子

在生活中，你可能常常会注意到阴影，却很少注意到明暗差异。实际上正是明暗差异给了物体立体感，虽然难以察觉，但它始络存在。

在三维图形中述语`着色(shading)`的真正含义就是：根据光照条件重建“物体各表面明暗不一的效果”的过程。着色器最初被发明出来就是为了重建光照产生的明暗现象（虽然现在它有了更多、更强大的功能）。物体向地面投下影子的现象，又被称为`阴影（shadowing）`

## 光源类型
- **平行光**（direction light）：顾名思义，平行光的光线是相互平行的，平行光具有方向。平行光可以看作是无限远处的光源（如太阳）发出的光。因为太阳距离地球很远，所以阳光到达地球时可以认为是平行的。平行光很简单，可以用一个方向和一个颜色来定义。
- **点光源光**（point light）：点光源光是从一个点向周围的所有方向发出的光。点光源光可以用来表示现实中的灯泡、火焰。我们需要指定点光源的位置和颜色。光线的方向将根据点光源的位置和被照射之处的位置计算出来，因为点光源的光线的方向在声明内的不同位置是不同的。
- **环境光**（ambient light）：环境光（间接光）是指那些经光源（点光源或平行光源）发出后，被墙壁等物体多次反射，然后照到物体表面上的光。环境光从各个角度射物体，其强度都是一致的。实际上，环境光是各种光被各种表面多次反射后形成的。我们认为环境光是“均匀”照射到物体表面上的，因为不必要去精确计算环境光的产生过程。比如说，在夜间打开冰箱的门，整个厨房都会有些微微亮，这就是环境光的作用。环境光不用指定位置和方向，只需要指定颜色即可。

## 反射类型
物体向哪个方向反射光，反射的光是什么颜色，取决于以下两个因素：入射光和物体表面的类型。入射光的信息包括入射光的方向和颜色，而物体表面的信息包括表面的颜色（也称基底色）和反射特性。
- **漫反射**（diffuse reflection）：是针对平行光或点光源而言的。漫反射的反射光在各个方向上是均匀的。如果物体表面像镜子一样光滑，那么光线就会以特定的角度反射出去；但是现实中的大部份材质，比如纸张、岩石、塑料等，其表面都是粗糙的，在这种情况下反射光就会以不固定的角度反射出去。漫反射就是针对后一种情况而建立的理想反射模型。在漫反射中，反射光的颜色取决于入射光的颜色、表面的基底色、入射光与表面形成的入射角。

<漫反射光颜色> = <入射光颜色> * <表面基底色> * cos(入射光与表面法线夹角)

- **环境反射**（enviroment/ambient reflection）：是针对环境光而言的。在环境反射中，反射光的方向可以认为就是入射光的反方向。**由于环境光照射物体的方式就是各方向均匀、强度相等的，所以反射光也是各向均匀的**。

<环境反射光颜色> = <入射光颜色> * <表面基底色>

<表面的反射光颜色> = <漫反射光颜色> + <环境反射光颜色>

## 根据光线和表面的方向（法向量）计算入射角
在程序中，我们没法直接说“入射角是多少度”。我们必须根据入射光方向和物体表面的朝向（即`法向量`）来计算出入射角。在创建三维模型时，我们无法预先确定光线将以怎样的角度照射到每个表面上。但是，我们可以确定每个表面的朝向。在指定光源的时候，再确定光的方向，就可以用这两项计算出入射角了。

我们可以通过计算两个矢量的[点积](https://www.jianshu.com/p/482abac8798c)，来计算这两个矢量的夹角余弦值cos0。`点积`运算非常频繁。

cos0 = <光线方向> . <法线方向>

即： <漫反射光颜色> = <反射光颜色> * <表面基底色 > * (<光线方向> . <法线方向>)

## 法线normal（表面的朝向）
物体表面的朝向，即垂直于表面的方向，又称`法线`或`法向量`。法向量有三个分量，向量（nx, ny, nz）表示从原点(0, 0, 0) 指向点(nx, ny, nz)的方向。

每个表面都有两个面，“正面”和“背面”。两个面各自具有一个法向量。平面的任意一点都具有相同的法向量，即一个平面只有一个法向量。即使有两个不同的平面，只要其朝向相同（两个面平行），法向量也相同。

```js
// math/Vector3.js
dot: function ( v ) {
  return this.x * v.x + this.y * v.y + this.z * v.z;
}
```

```js
const VSHADER_SOURCE =
    `attribute vec4 aPosition;
     attribute vec4 aColor; // 基底色
     attribute vec4 aNormal; // 法向量方向
     uniform mat4 uMvpMatrix;
     uniform vec3 uLightColor; // 入射光线颜色
     uniform vec3 uLightDirection; // 入射光方向，归一化的世界坐标下
     uniform vec3 uAmbientLight; // 环境光颜色
     varying vec4 vColor; // varying(可变的) variable
     void main() {
       gl_Position = uMvpMatrix * aPosition;
       vec3 normal = normalize(aNormal.xyz); // 对法向量归一化处理
       float nDotL = max(dot(uLightDirection, normal), 0.0); // 计算光线方向和法向量的点积
       vec3 diffuse = uLightColor * aColor.rgb * nDotL; // 计算漫反射光颜色
       vec3 ambient = uAmbientLight * aColor.rgb;
       vColor = vec4(diffuse + ambient, aColor.a); // 补上第4个分量aColor.a = 1
     }`
```

## 运动物体的光照效果
立方体旋转时，每个表面的`法向量`也会随之变化。

#### 坐标变换引起的法向量变化
- 平移变换不会改变法向量，因为平移不会改变物体的方向
- 旋转变换会改变法向量，因为旋转改变了物体的方向
- 缩放变换对法向量的影响较为复杂。如立方体先旋转了45度，再在Y轴上拉伸至原来的2倍的情况。此时法向量改变了，因为表面的朝向改变了。但是，如果缩放比例在所有的轴上都一致的话，那么法向量就不会变化。最后，即使物体在某些轴上的缩放比例并不一致，法向量也并不一定会变化，比如将立方体在Y轴方向上拉伸两倍，法向量就不会变化。

显然，在对物体进行不同变换时，法向量的变化情况较为复杂（特别是缩放变换时）。这时候，数学公式就派上用场了。

#### 魔法矩阵：逆转置矩阵
对顶点进行变换的矩阵称为`模型矩阵`。如何计算变换之后的法向量呢？只要将变换之前的`法向量`乘以`模型矩阵`的`逆转置矩阵`（inverse transpose matrix）即可。所谓`逆转置矩阵`，就是`逆矩阵`的转置。

逆矩阵的含义是：如果矩阵M的逆矩阵是R，那么R*M或M*R的结果都是单位矩阵。转置的意思是，将矩阵的行列进行调换（看上去就像是沿着左上 - 右下对角线进行了翻转）。

#### 规则：用法向量乘以模型矩阵的逆转置矩阵，就可以求得变换后的法向量。
求逆转置矩阵的两个步骤：
1. 求原矩阵的逆矩阵
2. 将上一步求得的逆矩阵进行转置

- Matrix4.setInverseOf(m) 使自身（调用本方法的Matrix4类型的实例）成为矩阵m的逆矩阵
- Matrix4.transpose() 对自身进行转置操作，并将自身设为转置后的结果

```javascript
const modelMatrix = new Matrix4() // 模型矩阵
const normalMatrix = new Matrix4() // 用来变换法向量的矩阵
// 根据模型矩阵计算用来变换法向量的矩阵
normalMatrix.setInverseOf(modelMatrix)
normalMatrix.transpose()
gl.uniformMatrix4fv(uNormalMatrix, false, normalMatrix.elements)
```

## 点光源光
与平行光相比，点光源光发出的光，在三维空间的不同位置上其方向也不同。所以，在对点光源下的物体进行着色时，需要在每个入射点计算点光源光在该处的方向。点光源颜色还是像根据每个顶点`法向量`和`平行光`入射方向来计算反射光的颜色的方法一样，只不过点光源的方向不再是恒定不变的，而要根据每个顶点的位置逐一计算。着色器需要知道点光源光自身的所在位置，而不是光的方向。

```javascript
const VSHADER_SOURCE =
    `attribute vec4 aPosition;
     attribute vec4 aColor; // 基底色
     attribute vec4 aNormal; // 法向量方向
     uniform mat4 uMvpMatrix;
     uniform mat4 uModelMatrix;
     uniform mat4 uNormalMatrix; // 用来变换法向量的矩阵
     uniform vec3 uLightColor; // 入射光线颜色（点光源）
     uniform vec3 uLightPosition; // 点光源位置（世界坐标系）
     uniform vec3 uAmbientLight; // 环境光颜色
     varying vec4 vColor; // varying(可变的) variable
     void main() {
       gl_Position = uMvpMatrix * aPosition;
       vec3 normal = normalize(vec3(uNormalMatrix * aNormal));
       vec4 vertexPosition = uModelMatrix * aPosition; // 计算顶点的世界坐标
       vec3 lightDirection = normalize(uLightPosition - vec3(vertexPosition)); // 计算光线方向并归一化
       float nDotL = max(dot(lightDirection, normal), 0.0); // 计算光线方向和法向量的点积
       vec3 diffuse = uLightColor * aColor.rgb * nDotL; // 计算漫反射光颜色
       vec3 ambient = uAmbientLight * aColor.rgb;
       vColor = vec4(diffuse + ambient, aColor.a); // 补上第4个分量aColor.a = 1 ，两者相加作为最终的颜色
     }`

```
首先使用模型矩阵`uniform mat4 uModelMatrix;`变换顶点坐标，获得顶点在世界坐标系中的坐标（即变换后的坐标）`vec4 vertexPosition = uModelMatrix * aPosition; `，以便计算点光源光在顶点处的方向。点光源向四周放射光线，所以顶点处的光线方向是由点光源光坐标减去顶点坐标而得到的矢量。点光源在世界坐标系中的坐标已传给了着色器中的uLightPosition，而前面也已经算出了顶点在世界坐标系中的坐标，这样就计算出了光线方向矢量lightDirection。注意，需要使用noramlize()函数进行归一化，以保证光线方向矢量的长度为1.0。最后，计算光线方向矢量与法向量的点积，从而算出每个顶点的颜色。

运行程序PointLightCube，你会发现效果更加逼真了。但是，如果仔细观察还是能发现一个问题：立方体表面上有不自然的线条。出现该现象的原因是`内插`过程中，WebGL系统会根据顶点的颜色，内插出表面上每个片元的颜色。实际上，点光源光照射到一个表面上，所产生的效果（即每个片元获得的颜色）与简单使用4个顶点颜色（虽然这4个顶点的颜色也是由点光源产生）内插出的效果并不完全相同（在某些极端情况下甚至很不一样），所以为了使效果更加逼真，我们需要对表面的每一点（而不仅仅是4个顶点）计算光照效果。

#### 更逼真：逐片元光照

```javascript
// Vertex shader program
const VSHADER_SOURCE =
    `attribute vec4 aPosition;
     attribute vec4 aColor; // 基底色
     attribute vec4 aNormal; // 法向量方向
     uniform mat4 uMvpMatrix;
     uniform mat4 uModelMatrix;
     uniform mat4 uNormalMatrix; // 用来变换法向量的矩阵
     varying vec4 vColor; // varying(可变的) variable
     varying vec3 vNormal;
     varying vec3 vPosition;
     void main() {
       gl_Position = uMvpMatrix * aPosition;
       vPosition = vec3(uModelMatrix * aPosition);
       vNormal = normalize(vec3(uNormalMatrix * aNormal));
       vColor = aColor;
     }`


// Fragment shader program
const FSHADER_SOURCE =
    `precision mediump float; // Precision qualifier
     uniform vec3 uLightColor;
     uniform vec3 uLightPosition;
     uniform vec3 uAmbientLight;
     varying vec3 vNormal;
     varying vec3 vPosition;
     varying vec4 vColor; // Receive the data from the vertex shader
     void main() {
        vec3 normal = normalize(vNormal);
        vec3 lightDirection = normalize(uLightPosition - vPosition);
        float nDotL = max(dot(lightDirection, normal), 0.0);
        vec3 diffuse = uLightColor * vColor.rgb * nDotL;
        vec3 ambient = uAmbientLight * vColor.rgb;
        gl_FragColor = vec4(diffuse + ambient, vColor.a);
     }`

```
为了逐片元计算光照，你需要知道：(1)片元在世界坐标下的坐标，（2）片元处表面的法向量。可以在顶点着色器中，将顶点的世界坐标和法向量以`varying`变量的形式传入片元着色器中，将顶点的世界坐标和法向量以`varying`变量的形式传入片元着色器，片元着色器中的同名变量就已经是内插后的逐片元值了。

顶点着色器使用模型矩阵乘以顶点坐标计算出顶点的世界坐标，将其赋值给`vPosition`变量。经过内插过程后，片元着色器就获得了逐片元的`vPosition`变量。也就是片元的世界坐标，类似地，顶点着色器将顶点的法向量赋值给`vNormal`变量，经过内插，片元着色器就获得了逐片元的`vNormal`变量，即片元的法向量。

片元着色器计算光照效果与顶点着色器一样，首先对法向量`vNormal`进行归一化，因为内插之后法向量可能不再是1.0了；然后，计算片元处的光线方向并对其归一化；接着计算法向量与光线方向的点积；最后分别计算点光源和环境光产生的反射光颜色，并将两个结果加起来，赋值给`gl_FragColor`，片元就会显示为这个颜色。

如果场景中有超过一个点光源，那么就需要在片元着色器中计算每一个点光源（当然还要环境光）对片元的颜色贡献，并将它们全部加起来。换句话说，有几个点光源，就得计算几次。