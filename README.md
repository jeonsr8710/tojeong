# 신년운수 토정비결

생년월일(음력/양력)을 넣으면 한 해의 길흉화복과 월별 운세를 뽑아 주는 웹페이지입니다.

- 파일 하나(`index.html`)로 동작합니다. 서버, 설치, 회원가입이 필요 없습니다.
- 음력 변환 데이터(1051년치)와 괘 산출 표가 모두 파일 안에 들어 있습니다.
- 인터넷이 없어도 계산과 화면은 그대로 동작합니다(글꼴만 기본 글꼴로 바뀝니다).
- 휴대폰, 태블릿, 데스크탑 화면 크기에 맞춰 자동으로 배치가 바뀝니다.

## 배포 상태 (GitHub Pages)

- 주소: https://jeonsr8710.github.io/tojeong/
- 저장소: https://github.com/jeonsr8710/tojeong (Public)
- Pages 소스: `gh-pages` 브랜치 / `/ (root)` — Deploy from a branch
- 첫 배포: 2026-12-15

### 수정할 때

`main` 과 `gh-pages` 두 브랜치에 같은 내용이 들어 있고, 실제로 서비스되는 쪽은 `gh-pages` 입니다.
파일을 고치면 두 브랜치에 모두 올려야 화면에 반영됩니다. `gh-pages` 에 올린 뒤 1~2분이면 자동으로 다시 빌드됩니다.

```
git push origin main
git push origin main:gh-pages
```

## 처음부터 새로 올릴 때

1. GitHub 에서 새 저장소(Repository)를 만듭니다. 이름은 예: `tojeong`
2. Public 으로 설정합니다. (Pages 는 무료 계정에서 Public 저장소만 됩니다)
3. `index.html` 과 `README.md` 를 `gh-pages` 브랜치에 올립니다. (이 저장소처럼 `gh-pages` 브랜치를 밀면 Pages 가 자동으로 켜집니다)
4. 저장소 → Settings → Pages 에서 Source 가 `Deploy from a branch`, Branch 가 `gh-pages`, 폴더가 `/ (root)` 인지 확인합니다.
5. 1~2분 뒤 아래 주소로 열립니다.

```
https://<깃허브아이디>.github.io/tojeong/
```

## 계산 방식

- 상괘 = (세는 나이 + 태세수) % 8
- 중괘 = (생일이 속한 달의 크기 + 월건수) % 6
- 하괘 = (음력 생일 + 일진수) % 3
- 위 셋을 합쳐 144괘 중 하나를 냅니다.

음력 변환은 한국천문연구원 음력 데이터를 옮겨 와 726건을 대조 검증했습니다.
풀이 글은 8괘 × 6문 × 3행의 뜻에 맞춰 새로 쓴 현대어이며, 옛 책 원문이 아닙니다.
