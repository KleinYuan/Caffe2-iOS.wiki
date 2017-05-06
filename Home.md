## Intro

[Caffe2](https://caffe2.ai/docs) is a deep learning framework that provides an easy and straightforward way for you to experiment with deep learning and leverage community contributions of new models and algorithms.

Most important thing is that the performance is good for mobile devices and here we share how Caffe2 rocks on iOS.

## Multiple level of developers

We here provide multiple versions for users in case that different people have different levels of requirements.

Check it out here: [Versions](https://github.com/KleinYuan/Caffe2-iOS/wiki/Versions)

## Scope

Main purpose of this repo is to share a project build natively based on Caffe2/ OpenCV 2/ Swift3, covering following features eventually (Scope):

- [X] A demo app able to show how you can wrap Caffe2/OpenCV2 together with Swift3 via Objective-C bridging

- [X] Feature to show a static image classifier with a pre-trained [Squeezenet](https://github.com/caffe2/models/tree/master/squeezenet) Caffe2 model

- [X] Feature to show a real time classifier via Camera with a pre-trained [Squeezenet](https://github.com/caffe2/models/tree/master/squeezenet) Caffe2 model

- [X] Feature allowing users to upload their own Photo to test the performance

- [X] Feature of a dashboard showing the performance of mobile device in real time

- [ ] Feature allowing users to upload their own Caffe2 model and test it

- [ ] Wrap with Metal GPU Acceleration when official code is out

- [ ] Feature allowing users to train a small number of datasets on mobile device

- [ ] *A CocoaPod to allow you guys setup everything with on click (which is friendly for mobile developers but potentially losing some flexibilities of Caffe2/OpenCV2 for Machine Learning Scientists, and therefore, still debatable)
