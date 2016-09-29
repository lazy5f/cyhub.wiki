# App Spec

1. File for Application Specification

> _tutorials
>> _tutorial1
>>> example1
>>>> apps
>>>> * ``` HelloCyhub.py ```

>>>> blocks
>>>> * MainWindowy.py
>>>> * Cone.py

* HelloCyhub.py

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

* **t**(title) : 
* **B**(Block) : 
* **C**(Connectivity) : 
* **D**(Data) : 
* **R**(Reference) : 
* **S**(Slot) : 