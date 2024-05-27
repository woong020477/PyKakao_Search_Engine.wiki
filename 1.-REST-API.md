# REST API 소개
카카오 API는 대부분의 기능을 REST API로 제공합니다.   
카카오톡 공유나 서비스 UI와 관련 있는 플러그인 성격의 일부 기능을 제외하고 모든 기능을 서비스 서버에서 REST API로 구현할 수 있습니다.   
또한 카카오 SDK가 지원하지 않는 카카오 API는 REST API를 통해 사용 가능합니다.   
   
REST API는 HTTP 요청을 보낼 수 있는 환경이라면 어디서든 이용 가능합니다.   
클라이언트에서 서버로, 또는 서버에서 서버로 요청을 보낼 수 있습니다.   
예를 들면 다음과 같은 환경에서 REST API를 사용할 수 있습니다.   

# Daum 검색 API
Daum 검색 API는 포털 사이트 Daum에서 방대한 웹 문서, 동영상, 이미지, 블로그, 책, 카페를 검색하는 기능을 제공합니다.   
검색 결과는 JSON 객체로 전달돼 서비스에서 자유롭게 출력하거나 활용할 수 있습니다.   

메서드 : GET   
URL : https://dapi.kakao.com/v2/search/web   
인증 방식 : REST API 키   

다음 검색 서비스에서 질의어로 웹 문서를 검색합니다.   
원하는 검색어와 함께 결과 형식 파라미터를 선택적으로 추가할 수 있습니다.   
응답 본문은 meta, documents로 구성된 JSON 객체입니다.   

<div align="left">
<img src="https://github.com/WoongJiKang/PyKakao_Search_Engine/blob/main/assets/img/REST_API_info.png" />
</div>

> 출처 : [Kakao Developers](https://developers.kakao.com/)   

# KoGPT API
KoGPT API는 다양한 한국어 과제를 수행할 수 있는 기능을 제공합니다.   
카카오브레인의 KoGPT는 방대한 데이터로 훈련된 [GPT-3](https://ko.wikipedia.org/wiki/GPT-3) 기반의 인공지능(Artifical Intelligence, AI) 한국어 언어 모델입니다.  
 KoGPT API로 KoGPT가 제공하는 기능을 REST API 방식으로 손쉽게 사용할 수 있습니다.   

메서드 : POST   
URL : https://api.kakaobrain.com/v1/inference/kogpt/generation   
인증 방식 REST API 키   

koGPT에게 제시어를 전달해 과제 수행을 요청하고 결과를 받습니다.   
REST API 앱 키를 헤더(Header)에 담아 POST 로 요청합니다.   
요청 시 Content-Type을 application/json으로 설정해야 합니다.   
KoGPT가 수행해야 할 과제에 대한 설명과 예시, 입력을 prompt 파라미터로 전달해야 합니다.   
[개념 및 용어](https://developers.kakao.com/docs/latest/ko/kogpt/common#intro-glossary)와 [구현 예제](https://developers.kakao.com/docs/latest/ko/kogpt/rest-api#sample)를 참고해 선택 파라미터의 값을 조정하면 요구사항에 더 잘 부합하는 결과를 유도할 수 있습니다.   

KoGPT가 요청을 성공적으로 처리하면 처리 결과를 응답 본문의 JSON 객체로 반환합니다. KoGPT가 생성한 결과 문장은 generations 하위의 text에서 확인할 수 있습니다.   

usage 하위의 토큰 사용량 정보를 참고해 결과 개선에 활용할 수 있습니다.   
토큰 사용량이 KoGPT의 총 토큰 수 제한을 초과해 충분한 결과를 얻지 못한 경우, prompt를 줄여 결과 토큰을 확보할 수 있습니다.   
만약 토큰 사용량에 여유가 있다면, max_tokens 값을 늘려 더 긴 생성 결과를 얻을 수 있습니다.   

요청 처리 시 1~10초의 지연 시간이 발생할 수 있습니다.   
에러 발생 시 [에러 코드](https://developers.kakao.com/docs/latest/ko/rest-api/reference#error-code)에서 원인을 확인합니다.   

<div align="left">
<img src="https://github.com/WoongJiKang/PyKakao_Search_Engine/blob/main/assets/img/REST_API_info2.png" />
</div>

> 출처 : [Kakao Developers](https://developers.kakao.com/)   

# 메시지 API

사용하려는 [기본 템플릿](https://developers.kakao.com/docs/latest/ko/message/message-template#type)에 따라 메시지를 JSON 형식으로 구성하여 보내는 기능입니다.   
템플릿 종류에 따라 메시지 구성 요소가 다르므로, [메시지 템플릿 구성 요소](https://developers.kakao.com/docs/latest/ko/message/message-template#component) 및 예제를 참고해 메시지를 구성합니다.   

메서드 : POST   
URL : https://kapi.kakao.com/v2/api/talk/memo/default/send   
인증 방식 엑세스 토큰   
> 사전 설정   
> [플랫폼 등록](https://developers.kakao.com/docs/latest/ko/getting-started/app#platform)   
> [카카오 로그인 활성화](https://developers.kakao.com/docs/latest/ko/kakaologin/prerequisite#kakao-login-activate)   
> [동의항목](https://developers.kakao.com/docs/latest/ko/kakaologin/prerequisite#consent-item)   
> 엑세스 토큰 인증을 위한 Redirect.URL 이동 시 권한 동의 항목이 표시됨   

액세스 토큰을 헤더에 담아 POST로 요청합니다. JSON 형식으로 구성한 기본 템플릿을 template_object 파라미터로 전달해야 합니다.

친구에게 메시지 보내기 요청 시에는 [피커](https://developers.kakao.com/docs/latest/ko/kakaotalk-social/common#picker-friends) 또는 [친구 목록 가져오기](https://developers.kakao.com/docs/latest/ko/kakaotalk-social/rest-api#get-friends) API의 응답으로 받은 uuid를 receiver_uuids 파라미터에 전달해야 합니다.   
한 번에 최대 5명의 친구에게 메시지를 보낼 수 있습니다.   

모든 친구에게 메시지 보내기 성공 시, 메시지 보내기에 성공한 사용자 uuid 목록인 successful_receiver_uuids 배열을 받습니다.   
일부 사용자에게만 메시지가 성공적으로 보내진 경우, successful_receiver_uuids와 함께 메시지 보내기에 실패한 사용자 목록과 실패 원인을 담은 failure_info 배열을 받습니다.   

<div align="left">
<img src="https://github.com/WoongJiKang/PyKakao_Search_Engine/blob/main/assets/img/REST_API_info3.png" />
</div>

> 출처 : [Kakao Developers](https://developers.kakao.com/)   
