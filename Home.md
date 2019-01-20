Welcome! You have to know about Django and DRF to use Jackal. It would be helpful to refer to the documents below.

* Django Document: https://docs.djangoproject.com/en/dev/
* Django REST Framework(DRF) Document: https://www.django-rest-framework.org/

> Jackal documents are currently being translated into English. There may be some un-translated Korean.

## Index

* [JackalAPIView](https://github.com/joyongjin/Jackal/wiki/JackalAPIView)
* [QueryFilter](https://github.com/joyongjin/Jackal/wiki/QueryFilter)
* [Inspect](https://github.com/joyongjin/Jackal/wiki/Inspect)
* [Generic APIViews](https://github.com/joyongjin/Jackal/wiki/Generic-APIViews)
* [Settings](https://github.com/joyongjin/Jackal/wiki/Settings)
* [Shortcuts](https://github.com/joyongjin/Jackal/wiki/Shortcuts)
* [Structures](https://github.com/joyongjin/Jackal/wiki/Structures)
* [Exceptions](https://github.com/joyongjin/Jackal/wiki/Exceptions)

> The contents of the above table of contents are not all of Jackal. Explore the code and find many convenience features.

## Start quickly.

First, install Jackal.

    $ pip install django-jackal

Then you are ready to use Jackal. Let's implement APIView using Jackal.

First, create a Model and a Serializer.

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

If you already know DRF, you are familiar with it. Next, create an APIView.

    class PostListView(APIView):
        def get(self, request):
            queryset = Post.objects.all()
            ser = PostSerializer(queryset, many=True)
            return Response(ser.data)

This simple APIView returns a list of all posts. It's not difficult here. But let's now implement filtering. You should filter the post list using the values from the GET parameter.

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

Well, the codes are longer. We just added filtering and searching on a few fields.
This is not good. What if we could filter out and search comments, tags, users, etc. in addition to posts?
That's terrible. Besides, it didn't even have pagination there!

Now let's use Jackal. 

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

It's clear and simple. Even pagination was implemented automatically!