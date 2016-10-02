# File Composition for Tutorial1

> _tutorials
>> _tutorial1
>>> example1
>>>> MainWindow.py  
>>>> Cone.py


# Introduction
cyhub를 활용한 example을 다루기 전에 일반적인 python, pyQt, vtk를 활용한 예제를 먼저 다루고자 합니다.
이 예제를 통하여 일반적인 Local환경의 Application 구성 방법을 알아볼 것이며, 이후 학습할 cyhub 기반 예제의 이해를 도울 것입니다.


# Implementation
불필요한 설명을 줄이기 위해 pyQt 일부 기능과 vtk의 기능은 cyhub의 _qapp와 cy_vtk를 사용 합니다.

#### MainWindow.py
```python
from PyQt5 import QtWidgets
from PyQt5.QtCore import pyqtSignal, pyqtSlot
import _qapp

# import module for Cone
from _tutorials._tutorial1.example1 import Cone


class MainWindow(QtWidgets.QMainWindow):

    # signal for 'change color'
    sig_change_color = pyqtSignal('int', 'int', 'int')

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)

        # Create Cone
        self.view = Cone.Cone()

        # Create widgets
        self.log = QtWidgets.QTextEdit()
        self.btn_change_color_random = QtWidgets.QPushButton('Change Color (Random)', clicked=self.on_change_color_random)
        self.btn_change_color_red = QtWidgets.QPushButton('Change Color (Red)', clicked=self.on_change_color_red)
        self.btn_get_color = QtWidgets.QPushButton('Get Color', clicked=self.on_get_color)

        # Connect sig(main) / slot(view)
        clicked_random = self.btn_change_color_random.clicked
        clicked_random.connect(self.view.on_change_color_random)
        self.sig_change_color.connect(self.view.on_change_color)

        # Organize layout.
        cw = QtWidgets.QWidget()
        self.setCentralWidget(cw)
        cw.setLayout(QtWidgets.QHBoxLayout())
        cw.layout().addWidget(self.view)

        widget_sig_slot = QtWidgets.QWidget()
        cw.layout().addWidget(widget_sig_slot)
        widget_sig_slot.setLayout(QtWidgets.QVBoxLayout())
        widget_sig_slot.layout().addWidget(self.log)
        widget_sig_slot.layout().addWidget(self.btn_change_color_random)
        widget_sig_slot.layout().addWidget(self.btn_change_color_red)
        widget_sig_slot.layout().addWidget(self.btn_get_color)

        # Show.
        self.show()

    @pyqtSlot()
    def on_change_color_random(self):
        s = self.log.toPlainText() + 'Color is Changed\n'
        self.log.setText(s)

    @pyqtSlot()
    def on_change_color_red(self):
        self.sig_change_color.emit(1, 0, 0)
        s = self.log.toPlainText() + 'Color is Changed to Red\n'
        self.log.setText(s)

    @pyqtSlot()
    def on_get_color(self):
        r, g, b = self.view.get_color()
        s = self.log.toPlainText() + 'Color : %.3f, %.3f, %.3f\n' % (r, g, b)
        self.log.setText(s)


main = MainWindow()
_qapp.exec_()
```

#### Cone.py
```python
from cyhub import cy_vtk
from PyQt5.QtCore import pyqtSlot

from random import random


class Cone(cy_vtk.Vtk_image_holder):

    def __init__(self, *args, **kwds):
        super().__init__(*args, **kwds)
        self.cone = cy_vtk.actor_cone()
        self.ren.AddActor(self.cone)

    def change_color(self, r, g, b):
        self.cone.GetProperty().SetColor(r, g, b)

        # update render
        self.view._RenderWindow.Render()

    @pyqtSlot()
    def on_change_color_random(self):
        rgb = [random() for _ in range(3)]
        self.change_color(*rgb)

    @pyqtSlot('int', 'int', 'int')
    def on_change_color(self, r, g, b):
        self.change_color(r, g, b)

    def get_color(self):
        r, g, b = self.cone.GetProperty().GetColor()

        return (r, g, b)
```