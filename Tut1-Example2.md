# File Composition for Tutorial1

> _tutorials
>> _tutorial1
>>> example1  
>>> example2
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
### HelloCyhub.py
* **S**(Slot) : 'main'의 'btn_change_color_random' 버튼에서 'clicked' signal과 'cone_view'의 'on_change_color_random' 슬롯을 연결 시킵니다.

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
        ('main', 'btn_change_color_random.clicked', 'cone_view', 'on_change_color_random')
    ]

    return t, B, C, D, R, S
```

# Block
### MainWindow.py (Main Block)
* Cone의 색상을 변경 할 self.btn_change_color_random 버튼을 생성 합니다.
* 버튼과 연결할 on_change_color_random 슬롯을 생성 합니다.
* 슬롯에서 발생하는 Log Message를 출력 할 TextEdit를 생성 합니다.

```python
from PyQt5 import QtWidgets

from cyhub.block import Block_meta, cyhub_slot


class MainWindow(QtWidgets.QMainWindow, metaclass=Block_meta):

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)

        self.log = QtWidgets.QTextEdit()
        self.btn_change_color_random = QtWidgets.QPushButton('Change Color (Random)', clicked=self.on_change_color_random)

    def initialize(self):
        """
        this method is called at end of 'compose_app'
        thus, R(reference) like 'self.cone' are available from now (not available in '__init__(..)')
        """

        # Organize layout.
        cw = QtWidgets.QWidget()
        self.setCentralWidget(cw)
        cw.setLayout(QtWidgets.QHBoxLayout())
        cw.layout().addWidget(self.view.as_widget())

        widget_sig_slot = QtWidgets.QWidget()
        cw.layout().addWidget(widget_sig_slot)
        widget_sig_slot.setLayout(QtWidgets.QVBoxLayout())
        widget_sig_slot.layout().addWidget(self.log)
        widget_sig_slot.layout().addWidget(self.btn_change_color_random)

        # Show.
        self.show()

    @cyhub_slot()
    def on_change_color_random(self):
        s = self.log.toPlainText() + 'Color is Changed\n'
        self.log.setText(s)
```

### Cone.py (Block)
* 색상을 입력받아 Cone의 색상을 변경하는 change_color method를 생성합니다.
* @cyhub_slot() decorator를 사용하여 on_change_color_random 슬롯을 생성 합니다.  
on_change_color_random에서는 random으로 색상을 변경합니다.

```python
from cyhub import cy_vtk
from cyhub.block import Block_meta, cyhub_slot
from random import random

class Cone(cy_vtk.Vtk_image_holder, metaclass=Block_meta):

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)
        self.cone = cy_vtk.actor_cone()
        self.ren.AddActor(self.cone)

    def change_color(self, r, g, b):
        self.cone.GetProperty().SetColor(r, g, b)

        # update render
        self.view._RenderWindow.Render()

    @cyhub_slot()
    def on_change_color_random(self):
        rgb = [random() for _ in range(3)]
        self.change_color(*rgb)
```