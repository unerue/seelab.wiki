### Naming variables

파이썬/C++/JavaScript 코딩 스타일 가이드
* [PEP8](https://www.python.org/dev/peps/pep-0008/)
* [Mypy](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
* [Facebook C++](https://github.com/facebook/hhvm/blob/master/hphp/doc/coding-conventions.md)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
* [Airbnb React](https://github.com/airbnb/javascript/tree/master/react)

```python
from typing import List, Optional
from torch import nn, Tensor

class Model(nn.Module):
    def __init__(self, num_classes: int, use_amp: Optional = None):
        self.num_classes = num_classes
        self.use_amp = use_amp
    def forward(self, inputs: List[Tensor]) -> Tensor
        outputs = self.model(inputs)
        return outputs
```

변수에 정수
```python
num_images: int = 10
images: List[str] = ['001.jpg', '002.jpg']

num_epochs: int = 3
step: Tuple[int] = [100, 200, 500]
```
```python
info_path
image_dir
image_ids
```

```cpp
std::string info_path
```

```python
import numpy as np

box: np.ndarray[np.float64] = np.array([10.1, 20.2, 30.1, 40.2], dtype=np.float64)
```