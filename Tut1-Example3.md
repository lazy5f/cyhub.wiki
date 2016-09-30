# File Composition for Tutorial1

> _tutorials
>> _tutorial1
>>> ...  
>>> example3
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
* **S**(Slot) : 'main'의 ```sig_change_color``` signal과 'cone_view'의 ```on_change_color``` Slot을 연결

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
        ('main', 'btn_change_color_random.clicked', 'cone_view', 'on_change_color_random'),
        ('main', 'sig_change_color', 'cone_view', 'on_change_color')
    ]

    return t, B, C, D, R, S
```

# Block
### MainWindow.py (Main Block)
* Cone Block(```cone_view```)의 ```on_change_color``` Slot과 연결 할 ```sig_change_color``` Signal 생성
* Signal 생성은 Slot과 달리 ```@pyqtSignal``` decorator 사용
* 단, Signal/Slot decorator의 arguments는 string 으로 사용  
(json 방식으로 coordinator, manager와 통신하기 때문에 object를 전달 할 수 없음)

```python
from PyQt5 import QtWidgets
from PyQt5.QtCore import pyqtSignal

from cyhub.block import Block_meta, cyhub_slot


class MainWindow(QtWidgets.QMainWindow, metaclass=Block_meta):

    sig_change_color = pyqtSignal('int', 'int', 'int')

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)

        self.log = QtWidgets.QTextEdit()
        self.btn_change_color_random = QtWidgets.QPushButton('Change Color (Random)', clicked=self.on_change_color_random)
        self.btn_change_color_red = QtWidgets.QPushButton('Change Color (Red)', clicked=self.on_change_color_red)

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
        widget_sig_slot.layout().addWidget(self.btn_change_color_red)

        # Show.
        self.show()

    @cyhub_slot()
    def on_change_color_random(self):
        s = self.log.toPlainText() + 'Color is Changed\n'
        self.log.setText(s)

    @cyhub_slot()
    def on_change_color_red(self):
        self.sig_change_color.emit(1, 0, 0)
        s = self.log.toPlainText() + 'Color is Changed to Red\n'
        self.log.setText(s)
```