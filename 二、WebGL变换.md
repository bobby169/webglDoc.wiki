# 矩阵变换（平移、旋转、缩放）

##### gl.uniformMatrix4fv(location,transpose,array)

##### 参数
- location:uniform变量的存储位置
- transpose:WebGL中必须设为false
- array:4x4矩阵

##### 参考THREE.js中的Matrix4.js
- makeTranslation(x,y,z)
- makeScale(x,y,z)
- makeRotationX(theta)
- makeRotationY(theta)
- makeRotationZ(theta)
- makeRotationAxis(axis,angle)
- lookAt(eye,target,up)

```js
// Vertex shader program
const VSHADER_SOURCE =
    `attribute vec4 a_Position; // attribute variable
     uniform mat4 u_xformMatrix;
     void main() {
       //gl_Position = a_Position;
       gl_Position = u_xformMatrix * a_Position;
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
// 为程序对象分配着色器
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

//获取由name参数指定的attribute变量的存储地址
let a_Position = gl.getAttribLocation(gl.program, 'a_Position');
//将数据(v0,v1,v2,v3)传递由location参数指定的attribute变量
gl.vertexAttrib3f(a_Position, 0.0, 0.0, 0.0);

let u_FragColor = gl.getUniformLocation(gl.program, 'u_FragColor');
gl.uniform4f(u_FragColor, 0.0, 1.0, 0.0, 1.0);//绿色
//gl.uniform4f(u_FragColor, 1.0, 0.0, 0.0, 1.0);//红色


var ANGLE = 60.0;
// Create a rotation matrix
var radian = Math.PI * ANGLE / 180.0; // Convert to radians
var cosB = Math.cos(radian), sinB = Math.sin(radian);

//旋转矩阵
var xformMatrix = new Float32Array([
    cosB, sinB, 0.0, 0.0,
    -sinB, cosB, 0.0, 0.0,
    0.0,  0.0, 1.0, 0.0,
    0.0,  0.0, 0.0, 1.0
]);

//缩放矩阵
// var Sx = 1.0, Sy = 1.5, Sz = 1.0;
// var xformMatrix = new Float32Array([
//     Sx,   0.0,  0.0,  0.0,
//     0.0,  Sy,   0.0,  0.0,
//     0.0,  0.0,  Sz,   0.0,
//     0.0,  0.0,  0.0,  1.0
// ]);

// Pass the translation distance to the vertex shader
let u_xformMatrix = gl.getUniformLocation(gl.program, 'u_xformMatrix');
//gl.uniformMatrix4fv(u_xformMatrix, false, xformMatrix);

//引入threejs的Matrix4
let matrix4 = new Matrix4();
//下面方法直接操作矩阵，没法串行同时修改
//matrix4.makeTranslation(0.5,0.5,0.0);
//matrix4.makeScale(0.5,0.5,0.5);
//matrix4.makeRotationX(30);

//下面方法可以串行同时修改
matrix4.setPosition({x:0.5,y:0.5,z:0.5});
matrix4.scale({x:0.5,y:0.5,z:0.5});

gl.uniformMatrix4fv(u_xformMatrix, false, matrix4.elements);


// Assign the buffer object to a_Position variable
gl.vertexAttribPointer(a_Position, 2, gl.FLOAT, false, 0, 0);

// Enable the assignment to a_Position variable
gl.enableVertexAttribArray(a_Position);

//清空绘图区之前的颜色
gl.clearColor(0.0, 0.0, 0.0, 1.0);

// Clear <canvas>
gl.clear(gl.COLOR_BUFFER_BIT);

//画一条线
//gl.drawArrays(gl.LINES, 0, 2);

//画一条系列相连的线
//gl.drawArrays(gl.LINE_STRIP, 0, 4);

//画一条系列相连且首尾相连的线
//gl.drawArrays(gl.LINE_LOOP, 0, 4);

//画一个三角形
gl.drawArrays(gl.TRIANGLES, 0, 3);

//画一个矩形
//gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);

//一系列三角形组成类似扇形的图形
//gl.drawArrays(gl.TRIANGLE_FAN, 0, 4);

```