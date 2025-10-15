原打算打算上传整个无人机飞行仿真虚拟机资源 （开箱即用） 
！！！ 但是，压缩包超过git限制

# 需要可以使用这个链接下载
https://www.alipan.com/s/jNav1dWPynZ

启动运行   root密码：123456
启动px4+gazebo
终端运行： 
cd ~/PX4_Firmware   
roslaunch px4 mavros_posix_sitl.launch
注：这时候终端会自动将gazebo启动，model为现在页面有的模型，可以通过insert进行插入新模型（已经将px4与gazebo模型库导入直接添加就好）

<img width="54" height="47" alt="image" src="https://github.com/user-attachments/assets/948caa8e-be76-47df-bcab-2df9c4813865" />

启动地面站：
点击运行即可（已经将启动文件处理为运行程序，源文件见文件夹qgc)
<img width="416" height="217" alt="image" src="https://github.com/user-attachments/assets/a3f79c5e-38ff-43ae-9221-e4a5cb8c1310" />

地面站会自动与gazbo中无人机建立连接，左上角会显示connectr,图为未连接
点击左上角plan
<img width="415" height="284" alt="image" src="https://github.com/user-attachments/assets/16066cfa-c0a4-4dd1-a5f5-578b677b9248" />

任务文件传入（就是跑自己的航线）：在任务模式，然后点击左边文件
<img width="416" height="228" alt="image" src="https://github.com/user-attachments/assets/45647a43-dcd9-444b-895a-87e5e04efd9d" />

使用 打开 上传plan文件，如果有之前失败的或者上传过，最好点击下面的清除，删去原任务（否则可能会报错），选定后，点击上传
<img width="309" height="275" alt="image" src="https://github.com/user-attachments/assets/221a02c8-0a9e-4b9d-87c3-b52d01cafae9" />

自定义区域上传：切换到围栏，点击多边形围栏，然后通过kml进行上传（这里可以拉动这个多边形调整为想要的形状，然后将区域坐标传入代码，生成kml上传（可能还有渐变操作，我没找到方法，就用这种比较笨的方式）），然后也要上传任务
<img width="416" height="247" alt="image" src="https://github.com/user-attachments/assets/c8e67c3a-c9e0-4e42-98a5-3935bcfac88f" />


切换回fly:
点击起飞，执行任务即可
运行结果
<img width="415" height="229" alt="image" src="https://github.com/user-attachments/assets/9240e8e4-8dea-4276-9812-877f76f16cbd" />

自定义修改：
可通过path_demo中这俩个文件进行处理，选定区域（建议在qgc中选定好，使用代码输入区域坐标，生成kml）
然后将自己算法规划的航路点传入generatr_misson生成plan文件
<img width="234" height="66" alt="image" src="https://github.com/user-attachments/assets/a2fdade2-5ba0-46b5-8e2a-aee7d0d25ca6" />




