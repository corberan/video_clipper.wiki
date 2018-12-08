假设你已经按  安装好依赖项

#### 对视频中出现的脸进行聚类操作：
 
`python .\face_clustering.py --step_duration=0.5 --frame_scale_rate=0.6 D:\Downloads\videos\77b66W1--DxLCnyltG66EIG-CQ_rmcvideo_1080P_1920_5120_192.mp4 D:\Downloads\videos\temp\201812081557`


上面的命令会对视频以每 0.5 秒取一帧的速度来进行人脸检测与识别，并保存人脸图片和特征数据到 `D:\Downloads\videos\temp\201812081557` 下。由于该视频分辨率为 1080P ，我的显卡（GTX 950M 2GB）没有足够多的显存来完成 dlib 的 cnn face detection 操作，所以对画面做了缩放 0.6 倍的处理。如果你的显存足够大的话，你可以让视频保持原比例，甚至可以在源码的 [face_clustering.py#L49](https://github.com/AlfnXd/video_clipper/blob/master/face_clustering.py#L49) 处将第二个参数改为 1 以上的数字来放大图片，以检测出更小更远处的人脸。

该视频（[https://www.vlive.tv/video/13536](https://www.vlive.tv/video/13536)）时长为 35:11 ，在 i5 7200U + GTX 950M 2GB + 8GB RAM 的配置下，执行上述命令共处理 4520 帧，花费时间 1:26:34 ，时间比为 1:2.5 。一般可以将 step_duration 设为 1，我这里为了得到更细致的识别结果来做演示所以改成了 0.5 ，增加了一倍的工作量。如果你的电脑配置比我的更差些，你还可以修改源码 [face_clustering.py#L52](https://github.com/AlfnXd/video_clipper/blob/master/face_clustering.py#L52) 处的第三个参数，将 100 改小一些，比如 50 。虽然这样可以提升速度，但是识别准确率会有所下降。

源码 [face_clustering.py#L60](https://github.com/AlfnXd/video_clipper/blob/master/face_clustering.py#L60) 处的参数 0.45 是聚类的阈值，越小则越严格，可能只是光照、角度或者表情有一定的变化，同一人的脸就会被分到不同类别中去；越大则越宽松，会出现长的相似的人的脸被分作同一类别的情况。建议设置得小一点，之后可以手动合并不同类别的人脸，比在一堆图片中分离不同人脸的工作量要小很多。

运行 `python .\face_clustering.py --help` 了解其他参数的用法，比如设定起始时间和结束时间。

#### 对人脸图片进行标识并适当整理

上一步完成之后， `D:\Downloads\videos\temp\201812081557` 下的目录结构是这样的：

```
D:\Downloads\videos\temp\201812081557
├── 0
│   ├── 252_0.jpg
│   ├── 266_0.jpg
│   ├── 280.0.jpg
│   ├── 308_0.jpg
│   ···
├── 1
│   ├── 294_0.jpg
│   ├── 308_1.jpg
│   ├── 420_0.jpg
│   ├── 448_0.jpg
│   ···
├── 2
│   ├── 322_1.jpg
│   ├── 336_1.jpg
...
...
└── face_to_descriptor.pickle
```

每个文件夹就是一个分类，文件夹下面的图片名称中包含了所在帧数，不要修改。