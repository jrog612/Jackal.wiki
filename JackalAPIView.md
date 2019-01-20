JackalAPIView is the core and starting point of the Jackal library. Once you inherit JackalAPIView, all of Jackal's features are available.

Jackal recommends using generic APIView for APIs that support generic such as List, Pagination, Create, Detail, Update, and Delete. However, if you want to create a custom generic or implement a simple API, you can inherit JackalAPIView.

JackalAPIView is inherited by the DRF APIView. Of course, everything within APIView can be used as it is.

## Reference

### Class variables

Most logic is designed to be implemented only by assigning the following class variables: This is the same structure as the Generic classes of DRF.

#### default_permission_classes: tuple or list

The problem with existing APIView is that you need to specify `the permissions_classes` every time.

As detailed in `General Purpose APIView pattern` we will describe below, this is a class variable for processing rights that are common to most APIs.

#### default_authentication_classes: tuple or list

Same as `default_permission_classes`.

#### model: Model class

This is basically returned from the getter function 'get_model'.

#### queryset: Queryset

This is basically returned from the getter function 'get_queryser'.

#### lookup_map: dict

This is a dictionary that maching django's url resolver parameter to filtering keywords.

example)

    class User(models.Model):
        kind = models.IntegerField()

    urlpatterns = [
        path('user/<int:user_kind>', UserDetailAPI.as_view()),
    ]

    class UserDetailAPI(JackalAPIView):
        model = User
        lookup_map = {
            'user_kind': 'type'
        }
    # GET /user/1
    >>> User.objects.get(type=1)

    # `user_kind` in url patterns, the real model field is `kind`


#### filter_map: dict

dictionary for `filter_map` function of QueryFilter. See [QueryFilter](https://github.com/joyongjin/Jackal/wiki/QueryFilter)

#### search_dict: dict

dictionary for `search` function of QueryFilter. See [QueryFilter](https://github.com/joyongjin/Jackal/wiki/QueryFilter)

#### extra_kwargs: dict

static value dictionary.

example)

    class User(models.Model):
        is_deleted = models.BooleanField(default=False)
    
    urlpatterns = [
        path('user/<int:user_id>', UserDetailAPI.as_view()),
    ]

    class UserDetailAPI(JackalAPIView):
        model = User
        lookup_model = {'user_id': 'id'}
        extra_kwargs = {
            'is_deleted': False
        }
    
    # GET /user/1
    >>> User.objects.get(id=1, is_deleted=False)

#### inspect_map: dict

dictionary for inspector. See [Inspect](https://github.com/joyongjin/Jackal/wiki/Inspect)

When you set `inspect_map`, all http verbs refer that. If you want a map that applies only to specific verbs, you can define like following.

`{http_verb}_inspect_map` ex) `put_inspect_map`

#### user_field: str

use when filter by `request.user`. See `get_user_queryset` function.

#### serializer_class: Serializer class

This is basically returned from the getter function 'get_serializer_class'.

#### query_filter: QueryFilter class

Queryfilter class for `get_filtered_queryset` function. Default is `JackalQueryfilter`.

#### inspector_class: Inspector class

Inspector class for `get_inspected_data` function. Default is `BaseInspector`.

### Getter 함수

만약 값을 가져올 때 조건을 붙이거나 특수한 로직을 넣고 싶다면 getter 함수를 오버라이딩 하면 됩니다. 거의 모든 클래스변수가 getter 를 이용하여 사용됩니다.

#### get_queryset(self)

모든 쿼리셋을 가져오는 로직에서 사용됩니다. 기본적으로 `queryset` 반환합니다.

#### get_model(self)

모든 모델을 가져오는 로직에서 사용됩니다. `model` 이 정의되어있다면 `model`을, 그게 아니라면, `get_queryset` 에서 모델을 가져와 반환합니다.

#### get_lookup_map(self, **additional)

`lookup_map` 을 반환합니다. additional 은 반환시에 `lookup_map` 과 합쳐진 채로 반환됩니다.

#### get_filter_map(self, **additional)

`filter_map` 을 반환합니다. additional 은 반환시에 `filter_map` 와 합쳐진 채로 반환됩니다.


#### get_extra_kwargs(self, **additional)

`extra_kwargs` 을 반환합니다. additional 은 반환시에 `extra_kwargs` 와 합쳐진 채로 반환됩니다.

#### get_query_filter_class(self)

`query_filter` 를 반환합니다.

#### get_serializer_class(self)

`serializer_class` 를 반환합니다.

#### get_serializer_context(self)

`serializer_class` 의 인스턴스를 생성할 때 주어질 context 를 가져옵니다. 기본값: `{}`

#### get_jackal_exception_handler(self)

`jackal_exception_handler` 를 가져옵니다. JACKAL settings 에 `EXCEPTION_HANDLER` 값을 지정했다면, 해당 함수를 가져옵니다.

#### get_inspector(self, request)

`inspector_class` 를 인스턴스화 하여 반환합니다.

#### get_cur_inspect_map(self)

GET 일땐 `get_inspect_map`, POST 일 땐 `post_inspect_map` 등 현재 http 동사에 맞는 inspect map 을 반환합니다.
만약 해당 값이 정의되어있지 않다면 `inspect_map` 을 반환합니다.

#### get_user_field(self)

`user_field` 를 반환합니다.

## Pre or Post 함수

Jackal 에서는 중요한 실행점의 전, 혹은 후를 손쉽게 오버라이딩 할 수 있게 다양한 pre 메서드와 post 메서드를 지원합니다.
아래는 전/후처리 함수가 실행되는 순서에 맞게 정렬되어 있습니다.

#### pre_check_permissions(self, request)

권한 체크가 실행되기 전에 호출됩니다. 정확하게는 `check_permissions` 함수가 실행되기 전입니다.

#### post_check_permissions(self, request)

권한 체크 종료된 후에 호출됩니다. 정확하게는 `check_permissions` 함수가 실행된 후입니다.

#### pre_method_call(self, request, *args, **kwargs)

사용자가 정의한, 혹은 Generic 에서 정의한 get, post, put, patch, delete 함수가 실행되기 전에 호출됩니다.

#### pre_check_object_permissions(self, request, obj)

`check_object_permissions` 함수가 실행되기 전에 호출. `check_object_permissions` 은 사용자가 직접 호출하는 함수기에 자동 실행되지 않습니다.

#### post_check_object_permissions(self, request, obj)

`check_object_permissions` 함수가 실행된 후에 호출. `check_object_permissions` 은 사용자가 직접 호출하는 함수기에 자동 실행되지 않습니다.

#### post_method_call(self, request, response, *args, **kwargs)

사용자가 정의한, 혹은 Generic 에서 정의한 get, post, put, patch, delete 함수가 실행된 후에 호출됩니다.

## Response 함수

DRF의 Response는 멋집니다. 하지만, 매번 그것을 import 하기는 귀찮습니다. JackalAPIView 에선 간단하게 response 객체를 만들 수 있습니다. import 없이 말이죠.

#### success(self, detail='success', **kwargs)

상태값 200과 함께 detail, 그리고 그 외의 kwargs 들을 response 합니다.

#### simple_response(self, result=None, status=200, headers=None, **kwargs)

Response 를 상속받지 않고도, Response 를 할 수 있습니다. 타이핑 몇번, 혹은 단축키 몇번이 그렇게나 귀찮습니다.

#### bad_request(self, **data)

상태값 400과 함께 data 로 주어진 key: value 값들을 리턴합니다.

#### forbidden(self, **data)

상태값 403과 함께 data 로 주어진 key: value 값들을 리턴합니다.

#### internal_server_error(self, **data)

상태값 500과 함께 data 로 주어진 key: value 값들을 리턴합니다.


## Core 함수

JackalAPIView 의 핵심 함수들입니다.

#### get_object(self, request, **kwargs)

When you need single object of model, you can use `get_object`.


    class TestAPI(JackalAPIView):
        model = Post
        lookup_map = {'post_id': 'id'}
        serializer_class = PostSerializer
        extra_kwargs = {'is_deleted': False}

        def get(self, request, **kwargs):
            obj = self.get_object(requset, **kwargs)
            cls = self.get_serializer_class()
            ser = cls(obj)
            return self.simple_response(ser.data)

    urlpatterns = [
        path('post/<int:post_id>', TestAPI.as_view())
    ]

`TestAPI` takes `post_id` from url parameter and get one object of Post by matched `id` with lookup_map. Also the condition `is_deleted=False` is added in `extra_kwargs`.

#### get_filtered_queryset(self, request, **kwargs)

List를 구현할 때는 특정한 조건에 맞게 필터링된 쿼리셋이 필요합니다. 그럴 땐 `get_filtered_queryset` 을 이용하면 됩니다.


    class TestAPI(JackalAPIView):
        model = Post
        lookup_map = {'user_id': 'author_id'}
        filter_map = {
            'deleted': 'is_deleted',
            'start_date': 'created_at__gte',
            'end_date': 'created_at__lte'
        }
        search_dict = {
            'all': ('title__contains', 'content__contains', 'author__name__contains'),
        }

        def get(self, request, **kwargs):
            queryset = self.get_filtered_queryset(requset, **kwargs)
            cls = self.get_serializer_class()
            ser = cls(queryset, many=True)
            return self.simple_response(ser.data)

    urlpatterns = [
        path('user/<int:user_id>/post', TestAPI.as_view())
    ]

`TestAPI` 는 URL parameter 로 온 user_id를 lookup_map 을 통해 Post의 author_id 필드에 대응시켜 필터링 합니다. 그 뒤에, filter_map 을 이용해서 GET parameter 로 온 값들을 필터링 합니다. 마지막으로, search_dict 를 통해 GET parameter로 검색 처리를 하고, 쿼리셋을 반환해줍니다.

#### get_user_queryset(self, request, queryset=None)

인증이 되어있는 view 에서 queryset 을 해당 인증된 유저로 필터링하고 싶을 때, 사용하는 함수입니다.


    class TestAPI(JackalAPIView):
        user_field = 'author'
        queryset = Post.objects.all()
        serializer_class = PostSerializer

        def get(self, request):
            queryset = self.get_user_queryset(request)
            assert queryset == Post.objects.filter(author=request.user)
            return self.success()

`get_user_queryset` 자체를 개별적으로 쓸 일은 거의 없을 겁니다. `get_filtered_queryset` 에서 해당 함수를 호출하기 때문입니다.

#### get_inspected_data(self, request)

Check the request body value using the inspector. See [Inspect](https://github.com/joyongjin/Jackal/wiki/Inspect) for details

    class TestAPI(JackalAPIView):
        inspect_map = {
            'author_id': {'required': True},
            'title': {'required': True},
            'content': {'default': 'no content'},
        }
        patch_inspect_map = {
            'title': {'required': True},
            'content': {'default': 'no content'},
        }

        def post(self, request):
            assert self.get_cur_inspect_map() == self.inspect_map
            return self.simple_response(request.inspected_data)
           
        def patch(self, request):
            assert self.get_cur_inspect_map() == self.patch_inspect_map
            return self.simple_response(request.inspected_data)
            
    
    >>> POST /test -d {'author_id': 1, 'title': 'Title', 'hi' 'Hi!'}
    >>> [Output] {'author_id': 1, 'title': 'Title', 'content': 'no content'},
    >>> PATCH /test -d {'author_id': 1, 'title': 'Title', 'hi' 'Hi!', 'content': 'Hello World'}
    >>> [Output] {'title': 'Title', 'content': 'Hello World'}

## General Purpose API pattern.

It's a great use to inherit JackalAPIView and create your own universal APIView. If you predefine the permissions that should be applied in common, you don't have to assign permissions to the view every time.

    class UserAPIView(JackalAPIView):
        default_permission_classes = (
            IsAuthenticated,
            IsUserObj,
        )
        default_authentication_classes = (
            UserAuthentication,
        )

UserAPIView turns the view into an authorized member only view.

Why not assign it to the general 'permission_classes' or 'authentication_classes' fields? The reason is that the authority of 'permission_classes' and 'authentication_classes' are overwritten when additional permissions are required in APIView that is implemented by inheriting 'UserAPIView'.
