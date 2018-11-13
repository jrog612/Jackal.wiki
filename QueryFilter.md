# Query Filter

QueryFilter 는 HTTP Request의 GET 파라매터를 쉽고 직관적이게 필터링하도록 도와주는 클래스입니다.


# Reference

### `__init__`(self, queryset, params=None):

queryset 에는 필터링의 기반이 되는 쿼리셋을 할당해야 합니다. 예를 들어 `Post` 모델을
필터링한다 하면, `Post.objects.all()` 이 될겁니다. 당연하게도, 꼭 `all()`을 할 필요는 없습니다. 원하는 그 어떤 형태라도 쿼리셋이라면 가능합니다.

params 는 `{filter_keyword: value}` 형태의 딕셔너리가 할당되야 합니다. 이에 대해서는 아래의 예시와 함께 살펴보십시오.

### filter_map(self, filter_map):

주어진 `filter_map`을 이용하여 필터링을 시행합니다. 자세한 사항은 예시 참조.

### search(self, search_dict, search_keyword_key='search_keyword', search_type_key='search_type'):

주어진 `search_dict`을 이용하여 필터링을 시행합니다. 자세한 사항은 예시 참조.

### extra(self, **kwargs):

일반 django 의 `filter` 함수와 동일합니다.

### get(self, raise_404=False, **kwargs):

`django` 의 `get` 과 마찬가지로, objects 하나를 가져옵니다. 만약 값이 여러개라면, first() 를 통해 하나를 가져옵니다. 또한 값이 존재하지 않을 경우,
None 을 반환하거나, `NotFound` 예외를 raise 하는데, 이는 `raise_404가` True 일 경우 입니다.

kwargs 항목을 통해 추가적 필터링을 할 수 있습니다.

### ordering(self, ordering_key='ordering'):

ordering_keyword 로 지정한 key 값을 `params` 에서 가져옵니다. 값은 콤마로 구분되는 문자열 하나여야 하며, 방식은 django 의 order_by 와 동일합니다.


# 예시

## filter_map

filter_map 함수는 주어진 dictionary(filter_map) 을 이용하여 필터링을 시행합니다.

    params = {
        'price_min': 12000,
        'price_max': 15000
    }

    f = QueryFilter(TestModel.objects.all(), params)

    filter_map = {
        'price_min': 'price__gte',
        'price_max': 'price__lte'
    }

    f.filter_map(filter_map)

    queryset = TestModel.objects.filter(price__gte=15000, price_lte=20000)

    assert queryset == f.queryset

filter_map 을 이용한 가장 간단한 필터링입니다. filter_map의 key는 params의 key와 매칭되며,
filter_map의 value는 queryset의 필터링 키워드가 됩니다.

#### 복합 쿼리

때로는 한 값에 대해서 여러개의 키워드를 대입시켜 검색하고 싶기도 합니다.
이럴 경우는 Django의 `Q`를 이용하면 편리하지만, Jackal에서는 어떻게 할까요? 간단합니다. `tuple` 혹은 `list` 형태로 작성하면 됩니다.


    params = {
        'multiple': '스타크'
    }

    f = QueryFilter(TestModel.objects.all(), params)

    filter_map = {
        # ...other filter

        'multiple': ( 'name__contains', 'phone__contains', 'email__contains'),
    }

    f.filter_map(filter_map)

    queryset = TestModel.objects.filter(
        Q(name__contains='스타크') |
        Q(phone__contains='스타크') |
        Q(email__contains='스타크)
    )

    assert f.queryset == queryset


#### 필터링 함수

QueryFilter는 GET parameter에 특화되도록 제작되었습니다. 하지만 GET parameter는 항상 문자열로 값이 바인딩되며, 이는 리스트 처리나 boolean 값 처리에 있어서 문제를 안겨줍니다.

이처럼 params의 값들에 대해서 전처리가 필요한 경우는 필터링 함수를 통해 해결합니다.

    params = {
        'tags': '이태원,맛집,수제버거',
        'is_closed': 'false'
    }

    f = QueryFilter(TestModel.objects.all(), params)

    filter_map = {
        # __to_list or __to_boolean are `query function`
        'tags__to_list': 'tags__in',
        'is_closed__to_boolean': 'is_closed'
    }

    f.filter_map(filter_map)

    queryset = TestModel.objects.filter(tags__in=['이태원', '맛집', '수제버거'], is_closed=False)

    assert f.queryset == queryset


filter_map 의 key 값 문자열 끝에 `__(함수명)` 을 넣어주면 Jackal Settings 에 등록되어있는 QueryFunctionStructure 를 순회하며 함수명에 일치하는 함수를 찾습니다.

만약 원한다면, `QUERY_FUNCTION_CLASSES`에 직접 정의한 필터링 함수를 등록할 수 있습니다. 자세한 사항은 [Structures](https://github.com/joyongjin/Jackal/wiki/Structures) 를 참조하세요.


## Search

웹사이트에서 검색은 빈번하게 요구됩니다.
QueryFilter 의 search 는 dictionary 형태로 주어진 검색조건에 맞춰 주어진 queryset 을 간단하게 처리합니다.

    params = {
        'search_keyword': '라니스터',
        'search_type': 'name'
    }

    f = QueryFilter(TestModel.objects.all(), params)

    search_dict = {
        'all': ( 'name__contains', 'phone__contains', 'email__contains'),
        'name': 'name__contains',
        'phone': 'phone__contains',
        'email': 'email__contains',
    }

    f.search(search_dict)

    queryset = TestModel.objects.filter(name__contains='라니스터')

예시에서는 검색 타입 중 name 을 선택하였기에, search_type 의 name 을 가져와 키워드로 삼았습니다.
만약 search_type 이 아예 없거나, 해당하는 값이 search_dict 에 없다면 all을 선택합니다.

> search_type 과 search_keyword 를 검색타입, 검색어의 기준으로 삼는 이유는
QueryFilter 클래스의 `search_keyword_key`, `search_type_key` 필드가 기본 값으로 되어있기 때문입니다.
search 함수에 각각 키를 덮어쓰는 항목이 존재합니다. 

위의 all 타입 조건을 보면 알 수 있듯, 복합 쿼리 역시 지원됩니다. 하지만 필터링 함수는 지원하지 않습니다.

## Ordering

GET param 에 ordering 값을 주면 됩니다. 콤마로 구분되며, 실제 order_by 함수에 들어가는 것과 동일하게
사용하면 됩니다.


    params = {
        'ordering': '-visit,created_time'
    }
    
    f = QueryFilter(TestModel.objects.all(), params)
    f.ordering()

    queryset = TestModel.objects.order_by('-visit', 'created_time')
    
    assert queryset == f.queryset


# JackalAPIView 사용 시

Generic APIViews 와 JackalAPIView 는 QueryFilter 를 손쉽게 사용하게 해줍니다.

JackalAPIView 의 `get_filtered_queryset` 함수는 QueryFilter 를 호출하여 필터링한 뒤의 쿼리셋을 반환합니다.
자세한 사항은 [JackalAPIView](https://github.com/joyongjin/Jackal/wiki/JackalAPIView) 참조
