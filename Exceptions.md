Jackal 의 모든 예외 클래스들은 `jackal_exception_handler`에 의해 범용적으로 처리되고 있습니다.

핸들러는 JackalAPIView 내에서 발생하는 모든 예외를 잡아서 해당 예외가 JackalAPIException 의 서브클래스인지 판단하고
적절한 행동을 합니다. JackalAPIException 외의 모든 예외는 그대로 돌려보내기에 다른 예외
로직에 영향을 주지도 않습니다.

예외는 다양할 수록 좋습니다. Jackal의 모든 예외들은 APIView 로직 내에서 쓰기에
최적화 되도록 구상했으며, APIView 내 어디서든 예외를 통해 원하는 결과를 도출할 수 있습니다.

Exception 은 매우 간단하면서 기본적인 코드로 구성되어 있습니다. 자세한 사항은 코드를 참조하십시오.

## 사용자 정의 예외

아래의 사항들만 기억하면 됩니다.

* `JackalAPIException` 을 상속
* `response_data` 함수 오버라이딩
* `status_code` 설정

`response_data`는 최종적으로 `Response` 객체에 담겨질 딕셔너리를 반환해야 합니다.

`status_code`는 응답의 HTTP Statue Code 값입니다.

## 기본 Exceptions

* BadRequest(message, context=None, **kwargs)  
* Forbidden(message, context=None, **kwargs)
* NotFound(message, filters, context=None, **kwargs)
* FieldException(field, message, context=None, **kwargs)
