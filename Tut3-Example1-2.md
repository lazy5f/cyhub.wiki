# File Composition for Tutorial3

> _tutorials
>> _tutorial3
>>> example1_2  
>>>> apps
>>>>> VolumeViewer.py

>>>> blocks
>>>>> Reader.py  
>>>>> Volume_0_1.py  
>>>>> Volume_app_0_1.py  
>>>>> HistogramControl.py  
>>>>> OpacityMapControl.py  
>>>>> ColorMapControl.py

> cyapp.py  
> cyapp_cfg.py  
> cymgr.py  
> cymgr_cfg.py  
> cycoord.py  
> cycoord_cfg.py  


# Introduction
이번 예제에서는 [[Tut3 Example1-1]]에 Customized Widget을 활용하여 Transfer Function 기능을 추가하는 과정을 학습하고자 합니다.  
우선, 이전 예제와 어떻게 작용하는지 Pipeline 구성을 통하여 살펴 보겠습니다.  
다음으로, 본 예제에서 제공되는 Histogram, OpacityMap, ColorMap과 같은 Customized Widget Block 활용법에 대해 살펴 보겟습니다.

### Pipeline
[[https://github.com/lazy5f/cyhub/blob/master/Images/Tutorials/Tutorial3/Tut3_Ex1_2_Pipeline2.png]]