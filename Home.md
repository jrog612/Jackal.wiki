### 문서 작성중... (20%)

-------------

환영합니다! Jackal 을 이용하기 위해서는 Django 와 DRF 에 대해서 알아야 합니다. 아래의 문서를 참조하시면 도움이 될 겁니다.

* Django Document: https://docs.djangoproject.com/en/dev/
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

먼저 모델과 serializer 입니다.

    class Post(models.Model):
        author = models.Foreignkey('auth.User', on_delete=models.CASECADE)
        title = models.CharField(max_length=50)
        content = models.TextField()
        created_at = models.DateTimeField(auto_now_add=True)
        is_deleted = models.BooleanField(default=False)


    class PostSerializer(serializers.ModelSerializer):
        class Meta:
            model = Post
            fields = '__all__'

DRF 를 알고 있다면 익숙할 겁니다. 그 다음에 APIView 하나를 만들어보죠.

    class PostListView(APIView):
        def get(self, request):
            queryset = Post.objects.all()
            ser = PostSerializer(queryset, many=True)
            return Response(ser.data)

이 간단한 APIView 는 모든 포스트 목록을 반환합니다. 여기까진 어렵지 않아요. 하지만 이제 필터링을 구현해 봅시다. GET parameter 에서 온 값들을 이용해서 포스트 목록을 필터링 해야 합니다.

    class PostListView(APIView):
        def get(self, request):
            queryset = Post.objects.all()
            p = request.query_params
            
            if p.get('is_deleted') is not None:
                queryset = queryset.filter(is_deleted=p['is_deleted'])
            
            if p.get('author') is not None:
                queryset = queryset.filter(author_id=p['author'])
                
            if p.get('search_keyword') is not None:
                kw = p.get('search_keyword')
                
                s_type = p.get('search_type')
                
                if s_type is None:
                    queryset = queryset.filter(
                        Q(title__contains=kw), Q(content__contains=kw), Q(author__name__contains=kw)
                    )
                elif s_type == 'title':
                    queryset = queryset.filter(
                        title__contains=kw
                    )
                elif s_type == 'content':
                    queryset = queryset.filter(
                        content__contains=kw
                    )
                elif s_type == 'author_name':
                    queryset = queryset.filter(
                        author__name__contains=kw
                    )
            
            ser = PostSerializer(queryset, many=True)
            return Response(ser.data)

음 코드가 늘어났네요. 단순히 몇가지의 필드에 대한 필터링과 검색 기능을 추가했을 뿐인데도요.
이건 좋지 않아요. 만약 우리가 포스트 외에도, 댓글, 태그, 유저 등을 필터링 하고 검색할 수 있게 해준다면 어떻게 될까요?
끔찍하군요. 게다가 저기엔 페이지네이션도 적용되지 않았습니다!

자 이제 Jackal 을 사용해봅시다. 

    from jackal.views.generics import PaginateListMixin, CreateMixin

    class PostListCreateAPI(PaginateListMixin, CreateMixin):
        queryset = Post.objects.all()
        serializer_class = PostSerializer
        filter_map = {
            'is_deleted': 'is_deleted',
            'author': 'author_id'
        }
        search_dict = {
            'all': ('title__contains', 'content__contains', 'author__name__contains'),
            'title': 'title__contains',
            'content': 'content__contains',
            'author_name': 'author__name__contains',
        }

깔끔해졌습니다. 그리고 명확하죠. 그럼에도 위와 같은 작동을 합니다. 심지어 페이지네이션까지 자동으로 구현되었습니다!

