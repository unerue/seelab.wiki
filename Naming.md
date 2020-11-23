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


```python
info_path
image_dir
image_ids
```

```cpp
std::string info_path
```