# Overviews
*  Deepfake Learning for Deepfakes Creation and Detection:A Survey. 2020 newest
  > A general technical survey of deepfake and its detection methods.It compares and concludes different models tested on mainstream datasets, shows the results on several metrics. The author just makes a conclusion, but not does any experiment. Compared to other surveys, this is the most general and intuitional one.
*  The Creation and Detection of Deepfakes : A Survey. 2020
 > Very detailed.Contain a large number of graphs. (I haven't finished reading this one.)
*  Deepfake Detection Current Challenges and Next Steps. 2020 
 > I have to stress that this survey doesn't provide any more useful information and its unreliable prediction for the future trends did make trouble for me.
*  The Emergence of Deepfake Technology:A Review.
> Rather than a technical review, it is a social review which tends to solve the Deepfake problem on a full range of aspects.
* State of the Art on: Deepfake Detection.
> A simple survey, OK and general.
***
# Detection
## Model
* 2018 Deepfake Video Vetection Using Recurrent Neural Networks. 
> This work uses CNN+LSTM and makes use of the inconsistency of the generative video.A simple pipeline model tested on a 300fake+300real self-collected dataset is proposed.Frames are cut to the same number and resized for LSTM. The dataset is too easy as fake videos are collected on the websites and are most likely being produced by out-of-date techniques.Besides,the dataset is small. In conclusion, this method has no practical value, in my point of view.
## About generalization
* 一种基于双流网络的Deepfake检测技术 2020 于鲲
> 原图+噪声流+EfficientNet(http://www.360doc.com/content/19/0918/19/7669533_861835495.shtml) 预测未来研究方向靠谱，压缩率问题，不同压缩率的共存体征提取
* Cross-Dataset Face Manipulation Detection 2020.4
> Not a good job,I think.This work combines a steganalysis method(to extract features) and convolution networks, and it says it utilizes metric learning,which however is a automatic supervised and lacks constraints.And it seems thst this work is just a mixture and the authors don't demonstrate anything(why this works but not just use).The result it shows is also weird,as it is not compared with any other existed methods and I just can't figure out the "good result" in its words.