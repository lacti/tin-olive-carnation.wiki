# overall

- user
  - cognito
- meta
  - dynamodb: graphdb?
  - article
  - comment
- image
  - s3

- client에서 aws sdk를 적극 활용, iam role도 적극 활용
- 추가로 필요한 부분에 대해서는 apigw+lambda로 api를 추가하여 이 역시 sdk로 묶어서 제공.
- 모든 spec은 serverless로 명시하고 serverless install로 서비스 구축이 가능할 수준의 명세를 작성
- lambda를 보다 쉽게 정의하고 swagger 등을 활용하여 sdk를 보다 쉽게 만들 수 있는 방법이 있는지 확인

## login

- cognito api 사용

## image

- client가 credential을 가지고 s3 upload를 수행
- upload된 s3 image를 감지하여 lambda가 image resizing을 수행
- 이후 관련된 meta에 대해 meta 등록 api 호출

## meta

- 사진과 함께 추가되는 description에 대한 api
- 혹은 comment, 하지만 comment는 아예 독립된 api로 분리하는 구조를 고민
- 혹은 favorite, 하지만 favorite도 아예 독립된 api로 분리
  - 를 위한 article 별 unique한 id를 url로부터 가져올 수 있는 구조를 고민