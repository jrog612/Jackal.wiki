제네릭 APIView 는 빈번하게 이루어질 작업들을 손쉽게 구현할 수 있도록,
필요한 기능들을 모두 미리 갖춰둔 APIView 입니다.

제네릭 APIView 를 상속받고, 필요한 클래스 변수들을 할당하는 것 만으로, 구현은 끝납니다.

해당 문서에서는 Jackal 이 기본적으로 제공하는 제네릭 APIView 를 살펴보고, 어떤 클래스 변수들을 할당해야 사용이 가능한지 설명할 것입니다.

## Generic vs Mixin?

`jackal.views.generics` 모듈을 보면, suffix 가 Generic 인 것도 있지만, Mixin 도 있습니다.
Mixin 은 사용자가 직접 상속받아 사용할 엔드클래스로, 직접적인 기능을 구현하고 있지는 않습니다.

실질적인 기능 구현은 모두 Generic 에서 담당하고 있으며, 이 문서에서도 Generic 을 설명할 겁니다.

> Mixin 들은 각 Generic 설명에서 소개할 예정입니다.

## ListCreateGeneric

`List`, `Create` 기능을 손쉽게 구현하게 해주는 제네릭입니다.

### List

* HTTP 동사: GET
* 실제 구동 함수: **list**(self, request, **kwargs)
* 사용 클래스 변수
    * queryset
    * serializer_class
    * filter_map
    * search_dict
    * extra_kwargs
    * lookup_map

`ListCreateGeneric`의 List 기능은 할당된 `queryset` 을 바탕으로 필터링을 거친 뒤,
할당된 `serializer_class`를 이용해 직렬화 후 반환합니다.

### Create

* HTTP 동사: POST
* 실제 구동 함수: **create**(self, request, **kwargs)
* 사용 클래스 변수
    * model
    * inspect_map (or post_inspect_map)

`ListCreateGeneric`의 Create 는 inspect 된 request body 를 이용해 할당된 `model` 에 즉시 create 요청을 보냅니다.

    def create(self, request, **kwargs):
        model = self.get_model()
        obj = model.objects.create(**request.inspected_data)
        return self.success(id=obj.id)
        
`request.inspected_data` 는 `initialize_request` 과정에서 자동으로 생성되며, `inspect_map` 을 할당하지 않았다면, `request.data`로 지정됩니다.

### Mixin

* `ListMixin`
* `CreateMixin`
* `ListCreateMixin`

## DetailUpdateDestroyGeneric

`Detail`, `Update`, `Destroy` 기능을 쉽게 구현해주는 제네릭입니다.

모두 공통적으로 `get_object` 함수를 이용하여 객체를 가져오기에, `model`, `lookup_map`, `extra_kwargs` 를 사용할 수 있으며, `model`은 필수이며, 하나의 객체를 가져올 수 있도록
`lookup_map`과 `extra_kwargs`를 지정해야합니다. 

### Detail

* HTTP 동사: GET
* 실제 구동 함수: **detail**(self, request, **kwargs)
* 사용 클래스 변수
    * model
    * serializer_class
    * lookup_map
    * extra_kwargs
    
`get_object`로 객체 하나를 가져온 뒤에, `serializer_class`로 직렬화 후 값을 반환합니다.
    
### Update

* HTTP 동사: PATCH
* 실제 구동 함수: **update**(self, request, **kwargs)
* 사용 클래스 변수
    * model
    * inspect_map (or patch_inspect_map)
    * lookup_map
    * extra_kwargs

`get_object`로 객체 하나를 가져온 뒤에, inspect 된 값으로 객체를 업데이트 시킵니다.

### Destroy

* HTTP 동사: DELETE
* 실제 구동 함수: **destroy**(self, request, **kwargs)
* 사용 클래스 변수
    * model
    * lookup_map
    * extra_kwargs

`get_object`로 객체 하나를 가져온 뒤에, 객체를 삭제합니다.

### Mixin

* `DetailMixin`
* `UpdateMixin`
* `DestroyMixin`
* `DetailUpdateMixin`
* `DetailDestroyMixin`
* `UpdateDestroyMixin`
* `DetailUpdateDestroyMixin`

## PaginateListGeneric

`PaginateList` 를 손쉽게 구현해주는 제네릭입니다.

### PaginateList

* HTTP 동사: GET
* 실제 구동 함수: **paginated_list**(self, request, **kwargs)
* 사용 클래스 변수
    * queryset
    * serializer_class
    * filter_map
    * search_dict
    * extra_kwargs
    * lookup_map
    * default_page_number
    * default_page_length
    * page_number_key (default='page_number')
    * page_length_key (default='page_length')

모든 기능이 `List` 와 동일하지만, 페이지네이션 기능이 추가되었습니다. 

`default_page_number` 를 통해 페이지 값이 주어지지 않았을 때의 기본 페이지 값을 지정할 수 있습니다. 

`default_page_length` 역시 `default_page_number` 와 동일하게 주어지지 않았을 때의 기본 값을 지정할 수 있는데,
만약 이 값을 할당하지 않으면, jackal_settings 내의 `PAGE_LENGTH`의 값을 따릅니다.

`request.query_params` 에서 온 page 값과, length 값의 키는 `page_number_key`, `page_length_key` 로 지정 가능합니다.

### Mixin

* `PaginateListMixin`

## LabelValueListGeneric

`PaginateList` 를 손쉽게 구현해주는 제네릭입니다.

### PaginateList

* HTTP 동사: GET
* 실제 구동 함수: **label_value_list**(self, request, **kwargs)
* 사용 클래스 변수
    * queryset
    * filter_map
    * search_dict
    * extra_kwargs
    * lookup_map
    * label_field (default='name')
    * value_field (default='id')
    
필터링된 `queryset` 을 LabelValueSerializer 를 통해 직렬화 합니다. 이 직렬화는 다음과 같은 구조를 만듭니다.

    [
        {'label': 'Test Item 1', 'value': 1},
        {'label': 'Test Item 2', 'value': 2},
        {'label': 'Test Item 3', 'value': 3},
    ]
    
serializer_class 를 할당할 필요 없습니다. 그냥 쿼리셋과 필요하다면 필터링 변수들을 지정하고, 해당 쿼리셋 내에서 label, value 가 될 항목들을 지정해주기만 하면 됩니다.


### Mixin

* `LabelValueListMixin`
