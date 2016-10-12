# File Composition for Tutorial1

> _tutorials
>> _tutorial3
>>> example1_1  
>>>> apps
>>>>> VolumeViewer.py

>>>> blocks
>>>>> Reader.py  
>>>>> Volume_0_1.py
>>>>> Volume_app_0_1.py

> cyapp.py  
> cyapp_cfg.py  
> cymgr.py  
> cymgr_cfg.py  
> cycoord.py  
> cycoord_cfg.py  



# Introduction
이번 예제에서는 Cyhub를 기반으로 'SimpleITK'를 활용하여 Dicom을 Load하고 'VTK'를 활용하여 Volume 렌더링 결과를 출력하는 예제를 학습하고자 합니다.  
Reader, Volume Block을 구현 할 것이며, 이를 활용하는 Main Block을 구현 하는 과정을 다룰 것입니다.

### Pipeline
[[https://github.com/lazy5f/cyhub/blob/master/Images/Tutorials/Tutorial3/Tut3_Ex1_1_Pipeline.png]]


# Implementation
* SimpleITK를 이용한 Dicom Read
* VTK를 활용한 Volume Render 결과 출력
* Transfer Function의 Preset 활용

# Application Specification

아래와 같이 app_spec 파일의 각 항목들을 지정하여 다양한 Block 활용이 가능한 App을 구성 할 수 있습니다.

### VolumeViewer.py
* **t**(title) : Application Title은  'Volume Viewer'으로 사용
* **B**(Block) : 'Volume_app_0_1'의 별칭을 'main'으로, 'Reader_0_1'의 별칭을 'reader'으로, 'Volume_0_1'의 별칭을 'volume'으로 사용
* **C**(Connectivity) : reader와 volume은 같은 process에서 존재해야 함
* **D**(Data) :  
 - load할 dicom data를 argument로 받도록 지정  
 - reader에서 data를 사용하도록 지정  
* **R**(Reference) :  
 - 'main' Block에서 'reader' Block을 'reader' 라는 별칭으로 사용
 - 'main' Block에서 'volume' Block을 'volume' 라는 별칭으로 사용  
 - 'volume' Block에서 'reader' Block을 'reader' 라는 별칭으로 사용
* **S**(Slot) : -

```python
def app_spec(dcm):
    t = 'Volume Viewer'
    B = [
        ('reader', 'Reader_0_1', [], {}),
        ('volume', 'Volume_0_1', [], {}),
        ('main', 'Volume_app_0_1', [], {}),
    ]

    C = [('reader', 'volume')]

    D = dict(
        reader=dict(dcm=dcm)
    )

    R = [
        ('main', 'reader', 'reader'),
        ('main', 'volume', 'volume'),
        ('volume', 'reader', 'reader'),
    ]
    S = [
    ]

    return t, B, C, D, R, S
```