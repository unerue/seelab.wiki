### Naming variables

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