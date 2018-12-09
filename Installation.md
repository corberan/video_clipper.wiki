#### tensorflow-gpu

安装 anaconda，通过 anaconda 安装 tensorflow-gpu，不再赘述，注意显卡驱动更新一下，不要低于 CUDA Toolkit 要求的版本。

#### Dlib

要使用针对亚洲人脸训练过的模型，你需要修改一点 Dlib 的源码。使用 `git clone https://github.com/davisking/dlib.git` 下载源码，打开 `tools/python/src/face_recognition.cpp` 文件，将

```
using anet_type = loss_metric<fc_no_bias<128,avg_pool_everything<
                                alevel0<
                                alevel1<
                                alevel2<
                                alevel3<
                                alevel4<
                                max_pool<3,3,2,2,relu<affine<con<32,7,7,2,2,
                                input_rgb_image_sized<150> // 这一句
                                >>>>>>>>>>>>;
```

修改为

```
using anet_type = loss_metric<fc_no_bias<128,avg_pool_everything<
                                alevel0<
                                alevel1<
                                alevel2<
                                alevel3<
                                alevel4<
                                max_pool<3,3,2,2,relu<affine<con<32,7,7,2,2,
                                input_rgb_image // 修改
                                >>>>>>>>>>>>;
```