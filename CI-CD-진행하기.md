## 코드 통합

1. `CodeSoom/DDD-Kurly-Clone-Order` Repository의 `main` 브랜치에 `pull_request`를 생성하면 Repository의 Actions 탭에서 커밋 메시지를 이름으로 하는 workflow가 실행되고 있는 것을 확인할 수 있다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/41d43fb4-1f2b-4acc-828c-93b0fd889e5d/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T024808Z&X-Amz-Expires=86400&X-Amz-Signature=5b4a39e9a9ba9f2a401e84725be9b9a3a842fddd4391aaf58b7542b3464a0d13&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    
2. 해당 workflow에서는 `ci.yaml`에 설정했던 `build` job이 실행되는 것을 UI로 확인할 수 있다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/439b713b-4fa5-4839-9032-a81603268259/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T024833Z&X-Amz-Expires=86400&X-Amz-Signature=86c4d2deb55797188db6928362d0d4628de273024f907b3b64c0c23df2e46add&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    

## 애플리케이션 배포

1. 애플리케이션 배포는 Github의 `Releases` 기능을 활용한다.
    
    ![스크린샷 2021-10-21 오전 11.12.56.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/118747f8-af9c-4d42-b977-9f2b60a07342/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-10-21_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.12.56.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T024855Z&X-Amz-Expires=86400&X-Amz-Signature=de293f38987579d5ba0cc7745617cb9a4b987d58e88eca8d27ec93189a1273a6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-10-21%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%252011.12.56.png%22)
    
2. 위 화면에서 `Releases`를 클릭하면 새로운 Release를 생성할 수 있는 버튼을 클릭해 이를 생성할 수 있다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/f1d466e8-2f55-4f94-a186-6e202127f39f/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T024920Z&X-Amz-Expires=86400&X-Amz-Signature=100c54011c8384e9f7db92c2b343f2ea264a2fdacda5a334928d2329cd51db36&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    
3. 그 버튼을 클릭하면 다음과 같은 화면을 볼 수 있다. 여기서 `Release title`을 입력하고 release할 `tag`를 선택해주면 release를 위한 준비는 끝난다. 그리고 상세 설명을 Description에 적어주면 된다.
    - 이 때, 주의할 점은 최신 커밋버전을 릴리즈하고 싶다면 새로운 태그를 생성하면 된다. 다른 태그를 선택해서 릴리즈한다면 프로젝트 코드가 그 태그 버전의 코드로 돌아가게 된다.
    - 그리고 `This is a pre-release` 를 선택하게 되면 Release가 `published`는 되지만 아직 `released`된 상태는 아니기에 CD workflow는 동작하지 않는다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4b33c80b-94b4-4a8d-8810-4b98bd3cf69b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T024942Z&X-Amz-Expires=86400&X-Amz-Signature=3fd6defac460fe59764ed36c8af5874b8be0bb1f7d47c24f3e272aa8a6d79f6e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    
4. `Publish release` 버튼을 클릭하고 다시 Actions 탭으로 가보면 `Kurly Clone Order CD` workflow가 동작하고 있는 것을 확인할 수 있으며 각 workflow는 `Release title`의 이름을 따른다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6218af0b-7483-44d2-a8b6-7fa013eec998/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T025005Z&X-Amz-Expires=86400&X-Amz-Signature=83f833420a33cb5237eb62b69809865adef72770fada0734aba4a8da31641284&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    
5. 진행중인 workflow를 클릭해보면 `upload` job이후에 `deploy` job이 실행되는 것을 확인할 수 있다.
    
    ![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/829f0bf5-8c3b-479d-b96a-3a4631556d30/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20211021%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211021T025024Z&X-Amz-Expires=86400&X-Amz-Signature=46e3ddf8d6a22ebf3c705ad92d175e7f9954626fa452c92f797555b56ba4c1e9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
    

## 로컬 개발환경을 위한 Docker Compose

로컬 개발환경을 편하게 설정할 수 있도록 Docker Compose 또한 사용해보았다. Deploy만을 위한 Repository가 따로 없는 관계로 CI/CD 과정에서는 아직 사용하고 있지 않지만 컨테이너를 여러개 사용한다면 각 컨테이너를 더 편리하게 다룰 수 있기에 추가해보았다.

사용법은 간단하다. 그냥 프로젝트의 최상단 디렉토리(`docker-compose.yaml` 파일이 위치한 곳)에서 다음 명령어를 입력하면 backend 컨테이너가 실행된다. 그 후에 `[localhost:8080](http://localhost:8080)` 으로 애플리케이션에 접근할 수도 있다.

```bash
$ docker-compose up

# 만약 데몬(백그라운드 프로세스)로 컨테이너를 실행하고 싶다면
$ docker-compose up -d
```

컨테이너를 종료하려면 다음 명령어를 입력하면 된다.

```bash
$ docker-compose down
```