SCSS 파일에 대한 오류를 잡기 위해 sass-lint를 추가했습니다.
기본 룰은 .sass-lint.yml 파일 안에 있습니다.
실제 `gulp sass` 태스크를 실행할 때 gem이 없다고 출력되면 아래 명령어로 `scss_lint` gem을 설치해주세요

```
# `_`에 주의하세요
gem install scss_lint 
```