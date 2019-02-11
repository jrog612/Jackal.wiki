inspect(검사)는 Jackal 이 특정한 데이터 딕셔너리를 `inspect_map`을 이용하여 검증된 데이터로 만드는
과정입니다.

`jackal.inspectors` 모듈 내에는 `Inspector` 가 존재합니다. 해당 검사자를 상속받아
사용자 정의 검사자를 만들 거나, 이용할 수 있습니다.

# Inspector

검사자는 jackal이 제공하는 기본 검사자입니다. 사용자 정의 검사자를 만들고 싶으시다면, 해당 클래스를
상속받으면 됩니다.

## Example

    target = {
        'title': 'I am Post.',
        'author': None,
        'content': 'Hello Jackal',
        'category_id': '21',
        'trash': 'trash!'
        'tags': []
    }
    inspect_map = {
        'title': {'required': True},
        'author': {'if_null': 'unknown'},
        'content': {},
        'category_id': {'type_to': int},
        'tags': {'if_null': lambda: list('jackal', 'django', 'drf')}
    }

    ins = Inspector(target, inspect_map)
    pprint(ins.inspected_data)

    >>> {
    >>>     'title': 'I am Post.',
    >>>     'author': 'unknown',
    >>>     'content': 'Hello Jackal',
    >>>     'category_id': 21,
    >>>     'tags': ['jackal', 'django', 'drf']
    >>> }

## Allow Map Options

검사자에게 주어지는 `inspect_map`에 사용이 가능한 옵션들 입니다.

기본적으로 `inspect_map`에 없는 값들은 모두 제외됩니다.

#### required

True 로 설정할 경우, 해당 값은 필수값으로, 없을 경우 `FieldException`을 발생합니다.

#### if_null

target의 값이 `none_values` 에 해당한다면, 바꿔줄 값입니다. `callable` 객체를 할당하면,
해당 객체를 실행한 결과를 반환합니다. (인자는 주어지지 않음)

또한 `jackal.inspectors.remove` 클래스로 if_null 값을 설정해주면, 해당 필드를 제외합니다. (none_values 일때)

#### type_to

주어진 `callable` 객체를 이용해 해당 값의 타입을 변환합니다. 값이 있을 때(none_values 가 아닐때)만 실행됩니다.

#### validator

validator 는 후술할 `Validator` 클래스를 할당하는 옵션입니다. `Validator`를 이용해 데이터를
검증하고, 검증에서 통과하지 못할 경우 `FieldException` 을 발생시킵니다.

## 순서

* 기대하지 않은 값들 제외
* 필수 값 체크
* 타입 변경
* 유효성(validate) 검사
* if_null 실행

## Specific method inspect

By default, `JackalAPIView` supports to set `inspect_map`. If you want to inspect specific HTTP method, set `{HTTP_METHOD_UPPER_CASE}_inspect_map`.

    class TestAPIView(JackalAPIView):
        inspect_map = {
            # this inspect map will work every http method.
        }
        POST_inspect_map = {
            # this inspect map will work only POST method.
        }

# Validator

검증자는 주어진 target 값이 유효한 데이터인지 검증하는 클래스입니다. 아주 간단한 구조로 이루어져있으며,
기본 `BaseValidator` 는 아무런 행위도 하지 않고 무조건 통과시켜주니, 반드시 상속을 받아 사용하시길 바랍니다.

### Example

    HourValidator(BaseValidator):
        def is_valid(self):
            if self.value < 0 or self.value > 60:
                self.invalid_message = '값은 0에서 60 사이여야 합니다.'
                return False
            
            if self.field_name != 'hour':
                self.invalid.message = '필드명이 반드시 hour 이어야 합니다.'
                return False
            
            return True
