Jackal 의 Settings 는 Django 와 DRF를 참조했습니다.

Django의 settings 파일 내에 `JACKAL` 딕셔너리를 정의함으로 Jackal`의 settings를
이용하실 수 있습니다.

## Reference

#### STATUS_CONDITION_CLASSES

기본값: `[]`

[Structures](https://github.com/joyongjin/Jackal/wiki/Structures) 참조

#### STATUS_READABLE_CLASSES

기본값: `[]`

[Structures](https://github.com/joyongjin/Jackal/wiki/Structures) 참조

#### QUERY_FUNCTION_CLASSES

기본값: `['jackal.structures.DefaultQueryFunction']`

[Structures](https://github.com/joyongjin/Jackal/wiki/Structures) 참조


#### CUSTOM_STRUCTURES

기본값: `{}`

[Structures](https://github.com/joyongjin/Jackal/wiki/Structures) 참조

#### EXCEPTION_HANDLER

기본값: `'jackal.exceptions.jackal_exception_handler'`

`JackalAPIException` 이 발생했을 때, `JackalAPIView` 에서 실행할 exception_handler 함수입니다.

파라미터는 `exception` 객체인 `exc`, 그외 정보를 제공하는 `context` 입니다.

#### APP_DIR

기본값: `None`

`startapp` 명령어를 통해 실행되는 `INSTALLED_APP`에 등록하는 Django의 앱 path 입니다.

Jackal의 명령어 `create_app` 을 이용할 때 외에는 쓰이지 않습니다.

### PAGE_LENGTH

기본값: `10`

`JackalPaginator`에서 기본적으로 사용될 한 페이지 당 최대 길이 입니다.

#### UNKNOWN_READABLE

기본값: `'unknown'`

`status_readable` 함수에서 등록되지 않은 상태값에 대해서 반환할 값을 설정할 수 있습니다.

#### DEFAULT_NONE_VALUES

기본값: `([], {}, '', None)`

`Inspector` 외의 Jackal 내의 다양한 로직들에서 None 값으로 인식할 값들입니다.
