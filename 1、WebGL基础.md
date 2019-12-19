- [WebGL入门教程(一)-初识webgl](http://www.cnblogs.com/bsman/p/6128447.html)
- [WebGL入门教程(二)-webgl绘制三角形](http://www.cnblogs.com/bsman/p/6146343.html)
- [WebGL入门教程(三)-webgl动画](http://www.cnblogs.com/bsman/p/6149470.html)
- [WebGL入门教程(四)-webgl颜色](http://www.cnblogs.com/bsman/p/6183110.html)
- [WebGL入门教程(五)-webgl纹理](http://www.cnblogs.com/bsman/p/6196871.html)
- [WebGL与three.js](http://www.cnblogs.com/bsman/p/6215427.html)

# WebGL基础

## 什么是WebGL？
WebGL的技术规范继承自免费开源的OpenGL标准，OpenGL ES 2.0基于**OpenGL着色器语言（GLSL）**，WebGL基于OpenGL ES 2.0，也使用GLSL ES编写着色器。

## WebGL 概念抽象
- **Shader** 着色器，**是存放图形算法的对象**。 相比于在 CPU 上单线程执行的 JS 代码，着色器在 GPU 上并行执行，计算出每帧数百万个像素各自的颜色。
- **Resource** 资源，**是存放图形数据的对象**。就像 JSON 成为 Web App 的数据那样，资源是传递给着色器的数据，包括大段的顶点数组、纹理图像，以及全局的配置项等。
- **Draw** 绘制，**是选好资源后运行着色器的请求**。要想渲染真实际的场景，一般需要多组着色器与多个资源，来回绘制多次才能完成一帧。每次绘制前，我们都需要选好着色器，并为其关联好不同的资源，也都会启动一次图形渲染管线。
- **Command** 命令，**是执行绘制前的配置**。WebGL 是非常有状态的。每次绘制前，我们都必须小心地处理好状态机。这些状态变更就是通过命令来实现的。Beam 基于一些约定大幅简化了人工的命令管理，当然你也可以定制自己的命令。

## 什么是着色器？
在OpenGL中，任何事物都在3D空间中，而屏幕和窗口却是2D像素数组，这导致OpenGL的大部分工作都是关于把3D坐标转变为适应你屏幕的2D像素。3D坐标转为2D坐标的处理过程是由OpenGL的图形渲染管线（Graphics Pipeline，大多译为管线，实际上指的是一堆原始图形数据途经一个输送管道，期间经过各种变化处理最终出现在屏幕的过程）管理的。图形渲染管线可以被划分为两个主要部分：第一部分把你的3D坐标转换为2D坐标，第二部分是把2D坐标转变为实际的有颜色的像素。

注：2D坐标和像素也是不同的，2D坐标精确表示一个点在2D空间中的位置，而2D像素是这个点的近似值，2D像素受到你的屏幕/窗口分辨率的限制。

图形渲染管线接受一组3D坐标，然后把它们转变为你屏幕上的有色2D像素输出。图形渲染管线可以被划分为几个阶段，每个阶段将会把前一个阶段的输出作为输入。所有这些阶段都是高度专门化的（它们都有一个特定的函数），并且很容易并行执行。正是由于它们具有**并行执行**的特性，当今大多数显卡都有**成千上万的小处理核心**，它们在GPU上为每一个（渲染管线）阶段运行各自的**小程序**，从而在图形渲染管线中快速处理你的数据。**这些小程序叫做着色器(Shader)**。

- **顶点着色器**（Vertex shader)：用来描述顶点特性（如位置、颜色等）的程序。**顶点**（vertex）是指二维或三维空间中的一个点，比如二维或三维图形的端点或交点
- **片元着色器**（Fragment[ˈfrægmənt] shader）：进行逐片元处理过程如光照的程序。**片元**（fragment）可以理解为像素（textl）

`顶点着色器`控制点的位置和大小，`片元着色器`控制点的颜色。`片元`就是显示在屏幕上的一个像素（严格意义上来说，`片元`包括这个像素的位置、颜色和其他信息）`片元着色器`的作用是处理`片元`，使其显示在屏幕上。

> 光栅化就是把顶点数据转换为片元的过程。片元中的每一个元素对应于帧缓冲区中的一个像素。
光栅化其实是一种将几何图元变为二维图像的过程。该过程包含了两部分的工作。第一部分工作：决定窗口坐标中的哪些整型栅格区域被基本图元占用；第二部分工作：分配一个颜色值和一个深度值到各个区域。光栅化过程产生的是片元。把物体的数学描述以及与物体相关的颜色信息转换为屏幕上用于对应位置的像素及用于填充像素的颜色，这个过程称为光栅化，这是一个将模拟信号转化为离散信号的过程。

顶点着色器和片元着色器之间发生了光栅化过程，一个顶点被光栅化为了多个片元，每一个片元都会经过片元着色器的处理。这里的光栅化出的图形有点像ps中的栅格化，即像素点是方形的。

#### 如何绘制圆形呢？
为了绘制一个圆点，我们需要将原先的方点“削”成圆形的。在片元着色器改动，只绘制圆圈以内的片元，这样就可以绘制出圆形的点了。

## 为什么需要着色器？
在三维场景中，仅仅用线条和颜色把图形画出来是远远不够的。你必须考虑，比如，光线照上去之后，或者观察者的视角发生变化，对场景会有些什么影响。着色器可以高度灵活地完成这些工作，提供各种渲染效果。这也就是当今计算机制作出的三维场景如此逼真和令人震撼的原因。

## 着色器和着色器程序对象

1. 创建着色器对象(gl.createShader())
2. 向着色器对象中填充着色器程序的源代码（gl.shaderSource()）
3. 编译着色器，二进制（gl.compileShader()）
4. 创建程序对象（gl.createProgram()）
5. 为程序对象分配着色器（gl.attachShader()）
6. 连接顶点和片元着色器程序对象（gl.linkProgram()）
7. 使用程序对象（gl.useProgram()）

**着色器对象**：着色器对象管理一个顶点着色器或一个片元着色器。每一个着色器都有一个着色器对象

**程序对象**：程序对象是管理着色器对象的容器。WebGL中，一个程序对象必须包含一个顶点着色器和一个片元着色器

```js
// 需要将字符串形式的着色器从js传给WebGL系统，并建立着色器
// 直接用GLSL着色器语言进行修改
const VSHADER_SOURCE =
    `void main() {
      gl_Position = vec4(0.0, 0.0, 0.0, 1.0); // Set the vertex coordinates of the point
      gl_PointSize = 10.0;                   // Set the point size
    }`;

// 片元着色器接收到的是经过光栅化处理后的片元值
const FSHADER_SOURCE =
    `void main() {
       gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0); // Set the point color
    }`;

//用js程序修改着色器要加attribute和uniform
// // Vertex shader program
// const VSHADER_SOURCE =
//     `attribute vec4 a_Position; // attribute variable
//     void main() {
//       gl_Position = a_Position;
//       gl_PointSize = 10.0;
//     }`;
//
// // Fragment shader program
// const FSHADER_SOURCE =
//     `precision mediump float;
//      uniform vec4 u_FragColor;
//      void main() {
//          gl_FragColor = u_FragColor;
//      }`;

let canvas = document.getElementById('webgl');
let gl = canvas.getContext('webgl');
//let gl = canvas.getContext('experimental-webgl');

// 创建顶点着色器对象
let vertShader = gl.createShader(gl.VERTEX_SHADER);
// 向着色器对象中填充着色器程序的源代码
gl.shaderSource(vertShader, VSHADER_SOURCE);
// 编译着色器
gl.compileShader(vertShader);

// 创建片元着色器对象
let fragShader = gl.createShader(gl.FRAGMENT_SHADER);
gl.shaderSource(fragShader, FSHADER_SOURCE);
gl.compileShader(fragShader);


// 创建程序对象
let shaderProgram = gl.createProgram();
gl.program = shaderProgram;
// 为程序对象分配着色器
gl.attachShader(shaderProgram, vertShader);
gl.attachShader(shaderProgram, fragShader);

// 连接程序对象
gl.linkProgram(shaderProgram);
// 使用程序对象
gl.useProgram(shaderProgram);

// 获取由name参数指定的attribute变量的存储地址
// let a_Position = gl.getAttribLocation(gl.program, 'a_Position');
// 将数据(v0,v1,v2,v3)传递由location参数指定的attribute变量
// gl.vertexAttrib3f(a_Position, 0.0, 0.0, 0.0);

// let u_FragColor = gl.getUniformLocation(gl.program, 'u_FragColor');
// gl.uniform4f(u_FragColor, 0.0, 1.0, 0.0, 1.0);//绿色
// gl.uniform4f(u_FragColor, 1.0, 0.0, 0.0, 1.0);//红色

// 清空绘图区之前的颜色
gl.clearColor(0.0, 0.0, 0.0, 1.0);

// Clear <canvas>
gl.clear(gl.COLOR_BUFFER_BIT);

// Draw a point
gl.drawArrays(gl.POINTS, 0, 1);

```

##### gl.clearColor(red,green,blue,alpha) //set clear color

清空绘图区之前的颜色

##### gl.clear(<buffer>:gl.COLOR_BUFFER_BIT/gl.DEPTH_BUFFER_BIT) //clear canvas

用背景色填充，擦除已经绘制的内容。即用之前指定的背景色清空绘图区域。

##### gl.drawArray(mode, first, count)

执行顶点着色器，按照`mode`参数指定的方式绘制图形

参数 `mode`可以绘制各种图形,接受以下常量
- gl.POINTS 一系列点
- gl.LINES 一系列单独的线段
- gl.LINE_STRIP 一系列连接的线段
- gl.LINE_LOOP 一系列连接的线段，首尾会相连
- gl.TRIANGLES 一系列单独的三角形
- gl.TRIANGLE_STRIP 一系列带状的三角形
- gl.TRIANGLE_FAN 一系列三角形组成类似扇形的图形

参数`first`指定从哪个顶点开始绘制（整数型）

参数`count`指定绘制需要用到多少个顶点（整数型）

##### gl.drawElements(mode, count, type, offset)

执行着色器，按照`mode`参数指定的方式，根据绑定到`gl.ELEMENT_ARRAY_BUFFER`的缓冲区中的顶点索引值绘制图形。

参数 `mode`同gl.drawArray参数`mode`

参数`count`指定绘制需要用到多少个顶点（整数型）

参数`type`指定索引值数据类型：gl.UNSIGNED_BYTE或gl.UNSIGNED_SHORT

参数`offset`指定索引数组中开始绘制的位置，以字节为单位

我们需要将顶点索引`indices`写入到缓冲区，并绑定到gl.ELEMENT_ARRAY_BUFFER上，其过程类似于调用gl.drawArrays()时将顶点坐标写入缓冲区并将其绑定到gl.ARRAY_BUFFER上的过程。也就是说，可以继续使用gl.bindBuffer()和gl.bufferData()来进行操作，只不过参数target要改为gl.ELEMENT_ARRAY_BUFFER

## 用js向GLSL中的顶点着色器传输数据

- **attribute变量**:传输那些与顶点相关的数据
- **uniform变量**：传输那些对于所有顶点都相同（或与顶点无关）的数据

#### 使用attribute变量步骤

1. 在顶点着色器中，声明attribute变量
2. 将attribute变量赋值给gl_Position变量
3. 向attribute变量传输数据

##### gl.getAttribLocation(program,name) [读]
获取由name参数指定的attribute变量的存储地址

##### 参数
- program:指定包含顶点着色器和片元着色器的程序对象
- name:指定想要获取其存储地址的attribute变量的名称

##### gl.vertexAttrib1f(location,v0) [写]
##### gl.vertexAttrib2f(location,v0,v1) [写]
##### gl.vertexAttrib3f(location,v0,v1,v2) [写]
##### gl.vertexAttrib4f(location,v0,v1,v2,v3) [写]
将数据(v0,v1,v2,v3)传递由location参数指定的attribute变量

```js
// 获取attribute变量的存储位置
var a_Position = gl.getAttribLocation(gl.program,'a_Position');

// 将顶点位置传输给attribute变量
gl.vertexAttrib3f(a_Position,0.0,0.0,0.0); //省略了第4个分量，第4个分量默认为1.0
```

#### 改变顶点颜色

1. 在片元着色器中准备uniform变量
2. 用这个uniform变量向gl_FragColor赋值
3. 将颜色数据从js传给该uniform变量

#### uniform变量（一致的、不变的数据）
向顶点着色器用attribute变量传数据，不过，只有顶点着色器才能用attribute变量，使用片元着色器时，就要用uniform变量。或者用varying变量

##### gl.getUniformLocation(program,name) [读]
获取指定名称为uniform变量的存储位置

##### gl.uniform1f(location,v0) [写] // 1为分量参数个数，f为float
##### gl.uniform2f(location,v0,v1) [写] 
##### gl.uniform3f(location,v0,v1,v2) [写] 
##### gl.uniform4f(location,v0,v1,v2,v3) [写]
将数据(v0,v1,v2,v3)传输给由location参数指定的uniform变量

```js
// 获取u_FragColor变量的存储位置
var u_FragColor = gl.getUniformLocation(gl.program,'u_FragColor');

// 将点的颜色传输到u_FragColor变量中
gl.uniform4f(u_FragColor,rgba[0],rgba[1],rgba[2],rgba[3]);
```

**注意：**
- canvas坐标原点在左上角，webGL坐标原点(0.0,0.0,0.0)在canvas中心
- 只有顶点着色器才能使用attribute变量，任用片元着器色要用uniform变量或varying变量
- uniform变量从js程序向顶点着色器和片元着色器传输“一致的”（不变的）数据

## 缓冲区对象
**缓冲区对象**（buffer object）可以一次性向着色器传入多个顶点数据。缓冲区对象是WebGL系统中的一块内存区域，我们可以一次性地向缓冲区对象中填充大量的顶点数据，然后将这些数据保存在其中，供顶点着色器使用。

使用缓冲区对象向顶点着色器传入多个顶点的数据，要下面五个步骤
1. 创建缓冲区对象 gl.createBuffer()
2. 绑定缓冲区对象 gl.bindBuffer(target, buffer)
3. 将数据写入缓冲区对象 gl.bufferData(target, data, usage)
4. 将缓冲区对象分配给一个attribute变量 gl.vertexAttribPointer(location, size, type, normalized, stride, offset)相比gl.vertexAttrib[1234]f系列函数只能一次向attribute变量分配（传输）一值，而gl.vertexAttribPointer可以将所有顶点数据一次性分配
5. 开启attribute变量 gl.enableVertexAttribArray(location)

#### gl.bindBuffer(target, buffer)
允许使用buffer表示的缓冲区对象并将其绑定到target表示的目标上

参数`target`表示如下中的一个：
- gl.ARRAY_BUFFER表示缓冲区对象中包含了顶点的数据
- gl.ELEMENT_ARRAY_BUFFER表示缓冲区对象中包含了顶点的索引值

参数`buffer`指定之前由gl.createBuffer()返回的待绑定的缓冲区对象

#### gl.bufferData(target, data, usage)
开辟存储空间，向绑定在target上的缓冲区对象中写入数据data

参数`target`为gl.ARRAY_BUFFER或gl.ELEMENT_ARRAY_BUFFER

参数`data`写入缓冲区对象的数据

参数`usage`表示程序将如何使用存储在缓冲区对象中的数据。该参数将帮助WebGL优化操作，但是就算你传入了错误的值，也不会终止程序（仅仅是降低程序的效率）如下常数：

- gl.STATIC_DRAW只会向缓冲区对象中写入一次数据，但需要绘制很多次
- gl.STREAM_DRAW只会向缓冲区对象中写入一次数据，然后绘制若干次
- gl.DYNAMIC_DRAW会向缓冲区对象中多次写入数据，并绘制很多次



#### gl.vertexAttribPointer(location, size, type, normalized, stride, offset)

将绑定到`gl.ARRAY_BUFFER`的缓冲区对象分配给由`location`指定的`attribute`变量

参数`location`指定待分配`attribute`变量的存储位置

参数`size`指定缓冲区中每个顶点的分量个数据（1到4）。若size比attribute变量需要的分量小，缺失分量将按照与gl.vertexAttrib[1234]f()相同的规则补全。如如，如果size为1，那么第2、3分量自动设为0，第4分量为1

参数`type`用以下类型之一来指定数据格式：
- gl.UNSIGNED_BYTE 无符号字节，uint8Array
- gl.SHORT 短整型，Int16Array
- gl.UNSIGNED_SHORT 无符号短整形，Uint16Array
- gl.INT 整型，Int32Array
- gl.UNSIGNED_INT 无符号整形，Uint32Array
- gl.FLOAT 浮点型，Float32Array

参数`normalize`传入true或false，表明是否将非浮点型的数据归一化到[0,1]或[-1,1]区间

参数`stride`指定相邻两个顶点间的字节数，默认为0

参数`offset`指定缓冲区对象中的偏移量（以字节为单位），即attribute变量从缓冲区中的何处开始存储。如果是从起始位置开始的，offset设为0

#### 类型化数组Float32Array等
- .get(index) 获取第index个元素值
- .set(index, value) 设置第index个元素值的value
- .set(array, offset) 从第offset个元素开始将数组array中的值填充进去
- .length 数组的长度
- .BYTES_PER_ELEMENT 数组中每个元素所占的字节数

```js
// 创建3个顶点，三角形。用到类型化数组
var vertices = new Float32Array([
    0.0, 0.5,   -0.5, -0.5,   0.5, -0.5
]);
var n = 3; // The number of vertices

// 创建缓冲区对象
var vertexBuffer = gl.createBuffer();

// 将缓冲区对象绑定到目标
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
// 向缓冲区对象中写入数据
gl.bufferData(gl.ARRAY_BUFFER, vertices, gl.STATIC_DRAW);

var a_Position = gl.getAttribLocation(gl.program, 'a_Position');

// 将缓冲区对象分配给a_Position变量，gl.vertexAttrib[1234]f系列函数为attribute变量分配值，只能分配一个值。
// 而gl.vertexAttributePointer方法可以一次性将大量整个顶点数据一次性分配给一个attribute变量
gl.vertexAttribPointer(a_Position, 2, gl.FLOAT, false, 0, 0);

// 开启attribute变量，与缓存区对象建立连接（为了使顶点着色器能够访问缓冲区内的数据，需要开启。缓冲区和attribute变量之间连接真正建立）
gl.enableVertexAttribArray(a_Position);
```
### 创建各种形状示例

```js
// Vertex shader program
const VSHADER_SOURCE =
    `attribute vec4 a_Position; // attribute variable
    void main() {
      gl_Position = a_Position;
      gl_PointSize = 10.0;
    }`;

// Fragment shader program
const FSHADER_SOURCE =
    `precision mediump float;
     uniform vec4 u_FragColor;
     void main() {
         gl_FragColor = u_FragColor;
     }`;

let canvas = document.getElementById('webgl');
let gl = canvas.getContext('webgl');
//let gl = canvas.getContext('experimental-webgl');

// 创建顶点着色器对象
let vertShader = gl.createShader(gl.VERTEX_SHADER);
// 向着色器对象中填充着色器程序的源代码
gl.shaderSource(vertShader, VSHADER_SOURCE);
// 编译着色器
gl.compileShader(vertShader);

// 创建片元着色器对象
let fragShader = gl.createShader(gl.FRAGMENT_SHADER);
gl.shaderSource(fragShader, FSHADER_SOURCE);
gl.compileShader(fragShader);


// 创建程序对象
let shaderProgram = gl.createProgram();
gl.program = shaderProgram;
//为程序对象分配着色器
gl.attachShader(shaderProgram, vertShader);
gl.attachShader(shaderProgram, fragShader);

// 连接程序对象
gl.linkProgram(shaderProgram);
// 使用程序对象
gl.useProgram(shaderProgram);


// var vertices_triangles = new Float32Array([
//     0, 0.5,   -0.5, -0.5,   0.5, -0.5
// ]);

var vertices_triangles_strip = new Float32Array([
    -0.5, 0.5,   -0.5, -0.5,   0.5, 0.5,　0.5, -0.5
]);

// Create a buffer object
var vertexBuffer = gl.createBuffer();

// Bind the buffer object to target
gl.bindBuffer(gl.ARRAY_BUFFER, vertexBuffer);
// Write date into the buffer object
//gl.bufferData(gl.ARRAY_BUFFER, vertices_triangles, gl.STATIC_DRAW);
gl.bufferData(gl.ARRAY_BUFFER, vertices_triangles_strip, gl.STATIC_DRAW);

// 获取由name参数指定的attribute变量的存储地址
let a_Position = gl.getAttribLocation(gl.program, 'a_Position');
// 将数据(v0,v1,v2,v3)传递由location参数指定的attribute变量
gl.vertexAttrib3f(a_Position, 0.0, 0.0, 0.0);

let u_FragColor = gl.getUniformLocation(gl.program, 'u_FragColor');
gl.uniform4f(u_FragColor, 0.0, 1.0, 0.0, 1.0);//绿色
//gl.uniform4f(u_FragColor, 1.0, 0.0, 0.0, 1.0);//红色


// Assign the buffer object to a_Position variable
gl.vertexAttribPointer(a_Position, 2, gl.FLOAT, false, 0, 0);

// Enable the assignment to a_Position variable
gl.enableVertexAttribArray(a_Position);

// 清空绘图区之前的颜色
gl.clearColor(0.0, 0.0, 0.0, 1.0);

// Clear <canvas>
gl.clear(gl.COLOR_BUFFER_BIT);

// 画一条线
gl.drawArrays(gl.LINES, 0, 2);

// 画一条系列相连的线
//gl.drawArrays(gl.LINE_STRIP, 0, 4);

// 画一条系列相连且首尾相连的线
//gl.drawArrays(gl.LINE_LOOP, 0, 4);

//画一个三角形
//gl.drawArrays(gl.TRIANGLES, 0, 3);

//画一个矩形
//gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

//一系列三角形组成类似扇形的图形
//gl.drawArrays(gl.TRIANGLE_FAN, 0, 4);

```
#### gl.drawArrays(mode, first, count) 执行顶点着色器，按照mode参数指定的方式绘制图形
- `mode` 指定绘制的方式，形状
- `first` 指定从哪个顶点开始绘制(整数型)
- `count` 指定绘制需要用到多少个顶点（整数型）

# GLSL ES 着色器语言

##### 矢量和矩阵
- 矢量 vec2、vec3、vec4 具有2、3、4个浮点数元素的矢量
- 矢量 ivec2、ivec3、ivec4 具有2、3、4个型数元素的矢量
- 矢量 bvec2、bvec3、bvec4 具有2、3、4个型数元素的矢量
- 矩阵 mat2、mat3、mat4 2x2、3x3、4x4的浮点数据元素的矩阵

```javascript
// 定义
vec3 position; // 由三个浮点数组成的矢量
ivec2 offset; // 由两个整数组成的矢量
mat4 mvpMatrix; // 4x4矩阵，每个元素是一个浮点数

// 构造函数
vec3 v3 = vec3(1.0, 0.0, 0.5);
vec2 v2 = vec2(v3); // (1.0, 0.0) 使用v3的前两个元素
vec4 = vec4(1.0); // (1.0, 1.0, 1.0, 1.0)

vec2 v2_1 = vec2(1.0, 3.0);
vec2 v2_2 = vec2(2.0, 4.0)
mat2 m2_1 = mat2(v2_1, v2_2); // (1.0, 2.0, 3.0, 4.0)
```

##### 变量

- Attribute变量：只能出现在顶点着色器，只能被声明全局变量，被用来表示顶点信息。
- uniform变量：可以用在顶点着色器和片无着色器中，必须是全局变量。只读的，可以是除数组或结构体之外的任意类型。如果顶点着色器和片元着色器中声明了同名的uniform变量，那么它就会被两种着色器共享，uniform变量包含“一致”(非逐顶点/逐片元的，各顶点或各片元共用)的数据，js应向其传递此类数据。比如，变换矩阵就不是逐顶点的，而是所有顶点共用的，所以它在着色器中是uniform变量
- varying变量：从顶点着色器向片元着色器传输数据。必须是全局变量。(变化的)我们必须在顶点和片元着色器中声明同名、同类型的varying变量。顶点着色器赋值给varying变量的值并不是直接传给了片元着色器的varying变量，这其中发生了光栅化的过程：根据绘制的图形，对前者（顶点着色器的varying变量）进行内插，然后再传递给后者（片元着色器varying变量）。varying变量类型只是能是：float,vec[234],mat[234]

```js
attribute vec4 a_Color;
attribute float a_Position;

uniform mat4 u_ViewMatrix;
uniform vec3 u_lightPosition;

varying vec2 v_TextCoord;
varying vec4 v_Color;
```
