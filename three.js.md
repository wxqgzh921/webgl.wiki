http://techbrood.com/threejs/docs/ <br/>
three.js面向对象的方式来构建程序，包含3个基本对象；场景（scene）,相机（camera）以及一个渲染器（renderer）.场景和相机代表了3D观察空间和数据模型，渲染器则包含了webgl绘图上下文和着色器。<br/>
**## 矩阵变换（Matrix transformations）**
three.js使用matrices来编码3d变换----位置平移（translations），旋转（rotations）和缩放（scaling）。每个3D对象有一个matrix用来保存该对象的位置，旋转和缩放因子。<br/>**## 快捷属性和matrixAutoUpdate**:1.修改对象的位置（position）,四元数（quaternion）,和缩放（scale）属性，然后交由three.js来根据这些属性重新计算对象矩阵：object.position.copy(start_position);object.quaternion.copy(quaternion);缺省情况下，matrixAutoUpdate设置为true,如果对象是静止的，或者想手动控制计算过程来获得更好的性能，可以设置为false;obejct.matrixAutoUpdate = false;在修改对象属性后，手动更新矩阵；object.updateMatrix();2.直接修改对象的矩阵(这种情况下，matrixAutoUpdate必须设置为false，并且确保不去调用updateMatrix，否则手动修改会自动计算所覆盖)，object.matrix.setRotationFromQuaternion(quaternion);object.matrix.setPosition(start_position);object.matrixAutoUpdate = false;<br/>**## 对象和世界矩阵**:对象的矩阵属性（matrix）保存了该对象相对于其父对象parent的变换，要获取世界坐标的变换，你必须访问对象的世界矩阵属性。当父对象或子对象发生变化时，你可以通过调用请求子对象的updateMatrixWorld 方法来更新 matrixWorld属性。

