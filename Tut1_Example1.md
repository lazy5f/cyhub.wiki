# File Composition for Tutorial1

> _tutorials
>> _tutorial1
>>> example1
>>>> apps
>>>> * HelloCyhub.py

>>>> blocks
>>>> * MainWindow.py
>>>> * Cone.py

# Application Specification

아래와 같이 app_spec 파일의 각 항목들을 지정하여 다양한 Block 활용이 가능한 App을 구성 할 수 있습니다.

### HelloCyhub.py
  * **t**(title) : Application Title은  'Hello Cyhub'으로 사용
  * **B**(Block) : 'MainWindow' Block의 이름은 'main'으로, 'Cone' Block의 이름은 'cone_view'으로 사용
  * **C**(Connectivity) : -
  * **D**(Data) : -
  * **R**(Reference) : 'main' Block에서 'cone_view' Block을 'view' 라는 별칭으로 사용
  * **S**(Slot) : -

```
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
### Main Block
```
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
