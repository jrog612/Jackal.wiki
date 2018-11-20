`shortcuts` 은 Jackal 에서 전역적으로 쓰이면서도, 간편한 기능들을 묶어둔 모듈입니다.

# Reference


## get_object_or_None(model, **fields)

`get_object_or_None` 함수는 주어진 모델을 `fields` 로 필터링 한 후, 가장 첫번째 값을
반환합니다. 만약 없다면 `None` 을 반환하죠.

## get_object_or_404(model, **fields)

Django의 그것과 동일합니다. 다만 Jackal 의 `NotFound` 에러를 발생합니다.

## model_update(instance, **fields)

주어진 `instance`를 `fields`의 값들로 할당, `save` 합니다.

## get_model(*args, **kwargs)

Django의 `get_model` 함수는 import 하기 성가셔 정의했습니다. 그냥 Django 의 `get_model` 함수 wrapper 입니다.

## operating(a, oper, b)

문자열로 된 '==', '<', '!=' 등의 비교 연산자를 이용해 비교를 해줍니다.

## status_checker(change_to, current, key)

`statue_loader` 를 이용하여 상태 조건 구조체를 불러온 뒤, 주어진 key 값으로 구조체에서 구조 하나를
꺼내와 상태 검사를 실행합니다.

* current 값에는 현재 상태가 와야 합니다.
* change_to 값에는 바꾸고자 하는 값이 옵니다. 

## status_readable(status, key)

`statue_loader` 를 이용하여 상태 문자화 구조체를 불러온 뒤, 주어진 key 값으로 구조체에서 꺼내와 반환합니다.

## gen_q(key, *filter_keywords)

`filter_keywords` 를 `key` 와 합쳐서 `Q` 노드를 생성해줍니다.

예시)

    gen_q('Jackal', 'name__contains', 'package__contains')
    >>> Q(name__contains='Jackal') | Q(package__contains='Jackal')

