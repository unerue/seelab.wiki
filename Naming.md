# Naming variables

파이썬/C++/JavaScript 코딩 스타일 가이드
* [PEP8](https://www.python.org/dev/peps/pep-0008/)
* [Mypy](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
* [Facebook C++](https://github.com/facebook/hhvm/blob/master/hphp/doc/coding-conventions.md)
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
* [Airbnb React](https://github.com/airbnb/javascript/tree/master/react)

## 들여쓰기
스페이스(space)와 탭(tab)을 섞어서 사용하지 않는다. VSCode를 사용할 시 탭의 스페이스 길이는 4이다.

## 문장의 종료
한 줄에 하나의 문장만 허용한다.

## 명명 규칙
### 클래스 생성 시 파스칼 표기법을 사용한다.

```
class PythonClass(SuperClass):
    def __init__(self):
        super().__init__()
        pass    
```





* 전역 변수
* 선언과 할당
* 클래스와 생성자
* 모듈
* 블록 구문
* 데이터형 확인하기
* 조건 확인하기
* 반환하기
* 순회하기
* 콜백 함수의 스코프
* 주석
* 공백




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