OpenCV is used to extract and match faces found in images.

## Java Bindings
[OpenPnP](http://openpnp.org/) maintains OpenCV Java bindings packaged with native libraries, seamlessly delivered as a turn-key Maven dependency.
- https://github.com/openpnp/opencv
- https://mvnrepository.com/artifact/org.openpnp/opencv

## Models
The JavaXT Media Server has been developed using the following models from [OpenCV Zoo](https://github.com/opencv/opencv_zoo)
- [face_detection_yunet_2023mar](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) is used to extract faces
- [face_recognition_sface_2021dec](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) is used for facial recognition

To use these models, simply download the `.onnx` files and put them in the `models` folder, `opencv` subfolder. Example:

![image](https://github.com/user-attachments/assets/0897a295-a42a-4718-b60f-03090ee88b38)



## Reference Code
The following code was used to help develop the JavaXT Media Server
- [face_recognize.cpp](https://github.com/opencv/opencv/blob/4.x/modules/objdetect/src/face_recognize.cpp)
- [FaceEngine.java](https://github.com/rh-id/a-jarwis/blob/master/ml-engine/src/main/java/m/co/rh/id/a_jarwis/ml_engine/provider/component/FaceEngine.java)
- [tutorial_dnn_face](https://docs.opencv.org/4.x/d0/dd4/tutorial_dnn_face.html)
