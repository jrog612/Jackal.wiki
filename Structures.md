구조체는 시스템 내에서 범용적으로 쓰일 데이터 구조를 정의한 뒤에, Django settings 에 해당 값을 등록함으로
전역적으로 사용이 가능해지는 구조화 패턴입니다.

`JackalBaseStructure` 를 상속받아 함수 혹은 딕셔너리 형태로 데이터를 정의합니다.

정의된 데이터는 반드시 `{prefix}_{이름}` 형태여야 하며, prefix 는 기본 값은 `'structure'` 이며, 구조체 클래스를 정의 시에 바꿀 수 있습니다. 함수일 경우엔 반드시 staticmethod 여야 합니다.
구조체는 `structure_loader` 함수를 이용해 불러올 수 있습니다.

## Example

아래는 Jackal 이 제공하는 3가지 기본 구조체이며, Jackal 의 기능과 관련이 되어있습니다.

### BaseStatusCondition(JackalBaseStructure)

`StatusCondition` 는 시스템 로직에서 필요한 다양한 상태 값의 변경에 대한 조건 체크를 용의하게 해주는 구조체입니다.

어떤 한 상태에서 다른 상태로 변경되기 위해 번거로운 처리들을 매번 하기는 성가십니다. 상태를 체크하는 함수를 만들더라도, 상태가 사용되는
객체마다 모두 상태 체크 함수를 만들어줘야 하죠.

`StatusCondition` 를 이용하여 상태 변경의 조건들을 정의해두면, jackal 의 shortcut 함수 중 하나인 status_checker 를 이용하여
그 어떤 객체의 상태건 모두 한번에 체크가 가능해 집니다.

해당 클래스를 상속받은 뒤, `settings.JACKAL` 내의 `STATUS_CONDITION_CLASSES` 에 클래스의 경로를 추가하면, 등록이 완료됩니다.


    order_status = {
        'wait': '주문이 막 접수되어 상품 준비 대기 중인 상태입니다.',
        'ready': '상품이 준비 되었습니다.',
        'delivering': '배송중입니다.',
        'delivered': '배송이 완료되었습니다.',
        'cancel': '주문이 취소되었습니다.',
    }
    order_status_int = {
        'wait': 0,
        'ready': 1,
        'delivering': 2,
        'delivered': 3,
        'cancel': 99,
    }

    MyStatusCondition(BaseStatusCondition):
        prefix = 'status'

        status_order = {
            'order_ver_str': {
                'ready': (
                    # 대기 중일 때만 상품 준비 상태로 변경 가능합니다.
                    ('==', 'wait'),
                ),
                'delivering': (
                    # 상품이 준비되어있거나, 준비 대기중일 때만 배송중으로 변경이 가능합니다.
                    ('==', 'wait'), ('==', 'ready')
                ),
                'delivered': (
                    ('==', 'delivering'), ('==', 'ready'), ('==', 'wait')
                ),
                'cancel': (
                    # 상품이 배송되기 전에만 취소가 가능합니다.
                    ('==', 'wait'), ('==', 'ready')
                )
            },
            # 숫자를 이용할 경우 더 많은 비교 연산자를 이용할 수 있습니다.
            'order_ver_int': {
                order_status_int['ready']: (
                    ('==', order_status_int['wait']),
                ),
                'delivering': (
                    ('<=', order_status_int['ready']),
                ),
                'delivered': (
                    ('<=', order_status_int['delivering']),
                ),
                'cancel': (
                    ('<', order_status_int['delivering']),
                )
            }
        }

    print(status_checker(change_to='ready', current='wait', key='order_ver_str'))
    >> True
    
## BaseStatusReadable(JackalBaseStructure)

`StatusReadable` 은 데이터 상으로 판별하는 상태 값을 사용자에게 직접 노출하기 위해서 readable 한 문자 값으로 변경할 때 사용되는
상태: 사용자표시값 매핑 구조체입니다.

jackal 의 `status_readable` `shortcut` 을 이용하여 정의한 구조체에서 손쉽게 사용자 표시용 상태 문자열을 불러오십시오.

해당 클래스를 상속받은 뒤, `settings.JACKAL` 내의 `STATUS_READABLE_CLASSES` 에 클래스의 경로를 추가하면, 등록이 완료됩니다.

    MyStatusReadable(BaseStatusCondition):
        prefix = 'status'

        status_order = {
            'order': {
                'wait': '상품준비중',
                'ready': '상품준비완료',
                'delivering': '배송중',
                'delivered': ''배송완료',
                'cancel': '주문취소'
            },
        }

    print(readable_status(order.status, 'order'))
    >> '배송완료'
    
## BaseQueryFunction

`QueryFilter` 에서 사용하게 될, 쿼리 함수들을 정의할 수 있는 클래스입니다.

해당 클래스를 상속받고, `settings.JACKAL` 내의 `QUERY_FUNCTION_CLASSES` 에 정의한 클래스의 경로를 추가하는 것으로 등록이 완료됩니다.

등록한 쿼리 함수들은 `filter_map` 내에서 사용 가능하게 됩니다.

> 다른 구조체와 달리, `QueryFunction` 구조체는 `JackalBaseStructure` 를 상속받지 않습니다.

    class MyQueryFunction(BaseQueryFunction):
        prefix = 'func' # you can customize

        @staticmethod
        def func_to_list(data):
            return data.split(',')

        @staticmethod
        def func_to_boolean(data):
            return data.lower() == 'true'


    filter_map = {
        # this will change to is_active. and value will change True or False
        'is_active__to_boolean': 'is_active',
        # string will split by comma and change to tags
        'tags__to_list': 'tag__in'
    }
    
> Jackal 은 기본적으로 `DefaultQueryFunction`을 제공합니다. 여기엔 `to_list`, `to_boolean` 함수가 미리 정의되어 있습니다.
해당 구조체는 설정의 기본 값으로 등록되어 있으며, 만일 설정을 덮어 쓸 경우, `DefaultQueryFunction` 역시 추가해주시면 좋습니다.

### 사용자 정의 구조체

위의 케이스는 Jackal 설정 내에 따로 항목이 존재하였지만, 사용자 정의 구조체를 쓸 땐 아래와 같은 형식으로
사용할 수 있습니다.

    # settings.py
    JACKAL = {
        'CUSTOM_STRUCTURES': {
            'my_structure': [
                'my.test.structures.MyStructure1',
                'my.test.structures.MyStructure2',
                'my.test.structures.MyStructure3',
            ]
        }
    }

    # my.test.structures.py
    class MyStructure1(JackalBaseStructure):
        prefix = 'st'
        
        @staticmethod
        def st_set1():
            return {
                'a': 'a'
            }
    
    
    class MyStructure2(JackalBaseStructure):
        prefix = 'st'
        
        st_set2 = {
            'b': 'b'
        }
    
    
    class MyStructure3(JackalBaseStructure):
        prefix = 'st'
        
        set3 = {
            'c': 'c'
        }
        
        @staticmethod
        def set4():
            return {
                'd': 'd'
            }
            
    pprint(status_loader('my_structure'))
    >>> {
    >>>     'set1': {
    >>>         'a': 'a'
    >>>     },
    >>>     'set2': {
    >>>         'b': 'b'
    >>>     }
    >>> }
