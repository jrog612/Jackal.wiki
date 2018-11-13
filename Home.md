환영합니다! Jackal 을 이용하기 위해서는 Django 와 DRF 에 대해서 알아야 합니다. 아래의 문서를 참조하시면 도움이 될 겁니다.

* Django Document: https://docs.djangoproject.com/en/2.1/
* Django REST Framework(DRF) Document: https://www.django-rest-framework.org/

## 목차

* [JackalAPIView](https://github.com/joyongjin/Jackal/wiki/JackalAPIView)
* [QueryFilter](https://github.com/joyongjin/Jackal/wiki/QueryFilter)
* [Inspect](https://github.com/joyongjin/Jackal/wiki/Inspect)
* [Generics APIViews](https://github.com/joyongjin/Jackal/wiki/Generic-APIViews)
* [Settings](https://github.com/joyongjin/Jackal/wiki/Settings)
* [Commands](https://github.com/joyongjin/Jackal/wiki/Commands)
* [Shortcuts](https://github.com/joyongjin/Jackal/wiki/Shortcuts)
* [Structures](https://github.com/joyongjin/Jackal/wiki/Structures)
* [Exceptions](https://github.com/joyongjin/Jackal/wiki/Exceptions)
* [Extra](https://github.com/joyongjin/Jackal/wiki/Extra)


## 빠르게 사용해보기

먼저 Jackal을 설치합니다.

    $ pip install django-jackal

Jackal 을 이용해서 APIView 를 구현해 봅시다.


    from jackal.views.generics import CreateMixin, DetailUpdateDestroyMixin, PaginateListMixin


    class Post(models.Model):
        title = models.CharField(max_length=50)
        content = models.TextField()
        created_at = models.DateTimeField(auto_now_add=True)


    class PostSerializer(serializers.ModelSerializer):
        class Meta:
            model = Post
            fields = '__all__'


    class PostListCreateAPI(PaginateListMixin, CreateMixin):
        queryset = Post.objects.all()
        serializer_class = PostSerializer
        post_inspect_map = {
        'title': {'required': True},
        'content': {}
    }


    class PostDetailUpdateDeleteView(DetailUpdateDestroyMixin):
        model = Post
        patch_inspect_map = {
            'title': {'required': True},
            'content': {}
        }
        serializer_class = PostSerializer
        lookup_map = {'post_id': 'id'}

Post 모델에 대한 list, create, detail, update, delete 가 모두 구현되었습니다.
간단하죠?

위의 코드와 관련이 있는 Jackal 의 기능들은 다음과 같습니다.

* Generic APIView - 제네릭 api view 들은 PaginateListMixin, CreateMixin 등과 같이 기능이 미리 정의되어 몇가지 값만 할당하여 사용하게끔 만들어진 api view 들입니다.
* Inspect - request의 body 데이터를 점검하는 작업을 합니다.
* JackalAPIView - Jackal 의 모든 Generic은 기본적으로 JackalAPIView 를 상속합니다.
