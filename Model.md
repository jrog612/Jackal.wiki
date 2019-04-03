# Model

## JackalModel

`JackalModel`은 soft delete 기능을 지원해주며, 기본 메니져 클래스와 soft delete가 적용된 매니저 클래스를 손쉽게 전환할 수 있게 해줍니다.

### Soft Delete

soft delete 를 사용하고 싶다면, `JackalModel` 을 상속받기만 하면 끝입니다. 그 외에 특별히 하실 일은 전혀 없습니다. 만일 기본적으로 soft delete 를 해제한 상태로 두고 싶다면 `soft_delete` 값을 `False`로 지정해주세요.

```
class TestModel(JackalModel):
    soft_delete = False # 기본 삭제가 soft_delete 로 작동하지 않게 됩니다.

# 혹은

test_model_obj.delete(soft=False)  # soft delete 를 사용하지 않은 삭제.
```

#### 기본 매니져

```
class TestModel(JackalModel):
    many_fields = models.ManyToManyField('ManyToManyTarget')

class TestChild(JackalModel):
    parent = models.ForeignKey(TestModel, on_delete=models.CASECADE)

TestModel.objects.all()  # use soft delete
TestModel.defaults.all()  # default manager.

test_obj.many_fields.defaults.all()  # many to many manger switching
test_obj.testchild_set(manager='defaults').all()  # reverse manager switching
```
