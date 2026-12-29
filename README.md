# FaceNet embeddings and classification

**[Rahul Kumar](https://github.com/RahulKumar-06-08-1999)** · Computer vision experiment with TensorFlow and a linear SVM

This project explores a two-stage recognition pipeline. A pretrained FaceNet network turns an aligned face into a numerical embedding. A separate classifier learns the labels in the example dataset. The original project notes below include an observed overfitting issue, which is important context when interpreting the examples.

| Stage | Implementation |
| --- | --- |
| Prepare the inputs | [Preprocessing](Facenet_Tensorflow-main/data_preprocess.py) and [face detection](Facenet_Tensorflow-main/detect_face.py) |
| Work with embeddings | [FaceNet helpers](Facenet_Tensorflow-main/facenet.py) and [classifier training](Facenet_Tensorflow-main/classifier.py) |
| Inspect inference | [Recognition script](Facenet_Tensorflow-main/face_recognition.py) and [original implementation notes](Facenet_Tensorflow-main/README.md) |

The repository includes a pretrained frozen TensorFlow graph and a saved classifier. Review the model paths, dataset directories and [Python dependencies](requirements.txt) before running the scripts. Use trusted model files and consented images. When evaluating a classifier trained on a small collection, keep separate recording sessions for training and testing. The example images illustrate individual predictions.

<details>
<summary><strong>Original examples and observations</strong></summary>

Facenet TensorFlow Project
predicted good in both
Images & Video

![rahulpredd1](https://user-images.githubusercontent.com/97044498/209320953-c0883f9f-6aa6-4d67-bc22-0702defa15df.png)
![rahulpred3](https://user-images.githubusercontent.com/97044498/209320960-3ee175f7-22ee-4685-b89c-5669c4c45d93.png)
![rahulpred2](https://user-images.githubusercontent.com/97044498/209320963-f2913c05-2e6e-4bd5-91f5-ce1f937aeee1.png)
![rahulpred](https://user-images.githubusercontent.com/97044498/209320966-38497929-2abb-4985-ad25-15362f5f1bd5.png)

IN VIDEOS ALSO PREDICTED GOOD
![Rahul sangpred](https://user-images.githubusercontent.com/97044498/209321135-a2bb9d00-0afe-4cdc-9e11-952d7df00ca2.png)

Some Overfitting Problem is Showning
![biasedpred](https://user-images.githubusercontent.com/97044498/209321315-badbf549-545c-4656-8a62-2ccfe694622c.png)
Overfitting is happen for lack of images(Less Image)

</details>
