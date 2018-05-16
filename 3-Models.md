> `/testapi/quickstart/models.py`

For this example, we've implemented a simple `Point` class with `int` attributes:

```python
class Point(models.Model):
    x = models.IntegerField(default=0)
    y = models.IntegerField(default=0)
```
