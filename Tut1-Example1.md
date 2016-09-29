# File Composition for Tutorial1

> _tutorials
>> _tutorial1
>>> example1
>>>> apps
>>>>> HelloCyhub.py

>>>> blocks
>>>>> MainWindow.py

>>>>> Cone.py

> cyapp.py

> cyapp_cfg.py

> cymgr.py

> cymgr_cfg.py

> cycoord.py

> cycoord_cfg.py


# Application Specification

아래와 같이 app_spec 파일의 각 항목들을 지정하여 다양한 Block 활용이 가능한 App을 구성 할 수 있습니다.

### HelloCyhub.py
* **t**(title) : Application Title은  'Hello Cyhub'으로 사용
* **B**(Block) : 'MainWindow' Block의 이름은 'main'으로, 'Cone' Block의 이름은 'cone_view'으로 사용
* **C**(Connectivity) : -
* **D**(Data) : -
* **R**(Reference) : 'main' Block에서 'cone_view' Block을 'view' 라는 별칭으로 사용
* **S**(Slot) : -

```python
def app_spec():
    t = 'Hello Cyhub'

    B = [('main', 'MainWindow', [], {}),
         ('cone_view', 'Cone', [], {})
    ]

    C = []

    D = dict()

    R = [
        ('main', 'view', 'cone_view')
    ]

    S = [
    ]

    return t, B, C, D, R, S
```


# Block Implementation
### MainWindow.py (Main Block)
* 모든 Block Class는 metaclass로 Block_meta를 사용 하여야 합니다.
* Main Block Class는 QtWidgets의 QMainWindow를 상속받아 사용합니다.
* Block Class의 initialize() method는 app composition을 마친 후에 호출 됩니다. 
* 즉, 'self.cone'과 같은 R(reference)는 initialize()가 호출 되는 시점부터 사용 가능 합니다.
* Qt Layout, Widget을 활용하여 MainFrame을 구성 할 수 있습니다.

```python
from PyQt5 import QtWidgets
from cyhub.block import Block_meta

class MainWindow(QtWidgets.QMainWindow, metaclass=Block_meta):
    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)

    def initialize(self):
        """
        this method is called at end of 'compose_app'
        thus, R(reference) like 'self.cone' are available from now (not available in __init__(..))
        """

        # Organize layout.
        cw = QtWidgets.QWidget()
        self.setCentralWidget(cw)
        cw.setLayout(QtWidgets.QVBoxLayout())
        cw.layout().addWidget(self.view.as_widget())

        # Show.
        self.show()
```

### Cone.py (Block)
* 모든 Block Class는 metaclass로 Block_meta를 사용 하여야 합니다.
* VTK를 활용한 Remote Rendering 지원을 위해서는 Vtk_image_holder를 상속 받아 사용합니다.
* Vtk_image_holder의 Renderer에 VTK Actor를 연결하여 VTK 파이프라인을 구성 할 수 있습니다.

```python
from cyhub import cy_vtk
from cyhub.block import Block_meta

class Cone(cy_vtk.Vtk_image_holder, metaclass=Block_meta):

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)
        self.cone = cy_vtk.actor_cone()
        self.ren.AddActor(self.cone)
```


# How to run a Local-App
* app_cfg 설정
  * Open cyapp_cfg.py
  * coord, mgr는 None으로 지정
  * cycode_prefix는 Tutorial 예제가 포함되어 있는 경로 지정 ('/' 대신 '.'으로 디렉토리 구분)
  * app은 실행 할 app_spec의 이름을 지정하고 전달할 arguments('[]')와 keywords('{}')를 지정

```python
# cyapp configure
coord_addr = None
mgr_addr = None
conn_trace_message = True

cycode_prefix = '_tutorials._tutorial1.example1'

# Specify this for running manager.
cyres_path = '_cyres'

app = 'HelloCyhub', [], {}
```

* run cyapp.py
  * cyapp.py 파일을 실행

[[https://github.com/lazy5f/cyhub/blob/master/Images/Tut1_Ex1.png]]


# How to run a Cloud-App