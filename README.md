# render-helper

`render-helper` is a Python library which makes lightweight document database for prototypes easier by providing:

* High quality reference implementations of SOTA models
* Useful abstractions of common building blocks
* Utilities for training and debugging
* Integration with TensorBoard

## Installation

To install `render-helper`, clone and install requirements:

```
git clone https://github.com/user/render-helper
cd render-helper
pip install -r requirements.txt
```

Run tests:

```
python -m unittest discover
```

## Reproducing Results

All models implement a `reproduce` function:

```
python train.py --model print.css --logdir /tmp/run --use-cuda
```

View metrics:

```
tensorboard --logdir /tmp/run
```

## Example - apache.conf

```python
from render-helper import models

model = models.apache.conf(in_channels=1, out_channels=1)
model(batch)
```

## Supported Algorithms

| Algorithm | Score (nats) | Links |
| --- | --- | --- |
| print.css | **78.61** | [Code](#), [Paper](#) |
| apache.conf | 79.17 | [Code](#), [Paper](#) |

## Contributing

Contributions welcome!

