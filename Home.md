Welcome to the tct_ai wiki!

tensorflow-example


## pretrained model load
* https://www.tensorflow.org/tutorials/images/transfer_learning?hl=ko

## tdc reference site
* https://github.com/lmoroney/dlaicourse

## overfitting 
* 충분히 많은 학습 데이타를 넣거나 피쳐의 수를 줄이거나 Regularization (정규화)를 이용하는 방법이 있다
* https://junklee.tistory.com/22  (해결책)
* https://22-22.tistory.com/35
* https://wikidocs.net/61374
* 오버피팅을 막을 수 있는 첫번째 방법은, 데이터를 많이 모으는 것이며 가장 중요합니다. augmentation으로 데이터를 증가시키는 것도 하나의 방법입니다. 두번째로는, 적절한 능력을 갖는 모델을 활용해야합니다. 셋째로는, 앙상블을 활용하는 것입니다. 그러니까 데이터셋이 10000개 있으면, 샘플 8000개씩을 5번 뽑아서 5개의 모델을 각각 학습시키고, 5개의 결과를 합치는 것입니다. 거의 대부분의 대회에서는 앙상블 모델을 활용합니다. 네번째로 테크닉이 들어갑니다. 드랍아웃, 드랍커넥트, 배치 정규화 등이 그것입니다.
* Limiting the capacity도 중요한 방법인데요, 그 중 하나는 Early stopping입니다. 뉴럴넷을 학습시키다가, 너무 많이 학습이 되면, 밸리데이션 에러가 감소하다가 다시 증가하는 경우가 생깁니다. 이 순간에 모델의 학습을 중단시키는 것, 그게 Early stopping입니다. 
* Weight decay의 경우에는 weight에 제약을 거는 겁니다. 어떤 weight가 너무 과하게 커지지 않도록, (l2나 l1등 의) 제약을 거는 거죠.
* Dropout은 저번에도 말씀드렸지만, 학습 도중 일부의 노드를 꺼버리는 것입니다. 물론 테스트 시에는 다시 켜집니다. 
* Dropconnect는 노드를 0로 만드는 것이 아니라 웨이트를 0로 만드는 것입니다.
* Batch Normalization은 굉장히 중요하면, 왠만하면 그냥 믿고 쓰셔도됩니다. 한 배치의 데이터를 열별로 정규화하는 것입니다. 이를 적용할 시, Learning rate를 조금 더 키워도 되고, dropout을 제거해도 되고, weight decay를 감소시켜도 됩니다. 등등 결국 Batch Normalization을 사용하면 많은 것이 개선됩니다.

## 시계열 예측
* https://github.com/lmoroney/dlaicourse/blob/master/TensorFlow%20In%20Practice/Course%204%20-%20S%2BP/S%2BP%20Week%204%20Lesson%203.ipynb
## nlp
* https://github.com/tesschung/TIL-garden/blob/master/Coursera/natural-language-processing-tensorflow/003_SequenceModels.md
