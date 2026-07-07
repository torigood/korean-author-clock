# Korean Author Clock

문학 속 시간 표현으로 현재 시간을 보여주는 웹 시계입니다.  
영어 원문과 한국어 번역문을 함께 담고 있으며, 화면 왼쪽 위의 `한국어 / English` 토글로 표시 언어를 바꿀 수 있습니다.

## Live Site

GitHub Pages 배포 후 아래 주소에서 사용할 수 있습니다.

```text
https://torigood.github.io/korean-author-clock/
```

## Features

- 00:00부터 23:59까지 1440분 단위 quote 데이터
- 한국어 / English 언어 전환
- 현재 시간에 맞는 문장 자동 표시
- 문장 안의 시간 표현 볼드 처리
- 일부 누락 시간은 가장 가까운 사용 가능한 quote로 fallback
- GitHub Pages 정적 배포

## Data Format

quote 데이터는 `data.json`에 있습니다. 현재 포맷은 아래처럼 단순화되어 있습니다.

```json
{
  "time": "13:51",
  "timeString": "1:51 p.m.",
  "timeString_ko": "오후 1시 51분",
  "quote": "Which meant that now, at 1:51 p.m., lower Manhattan was a nightmare.",
  "quote_ko": "그 말은 지금, 오후 1시 51분의 로어 맨해튼이 악몽 같다는 뜻이었다.",
  "title": "Brilliance",
  "author": "Marcus Sakey",
  "status": "ready"
}
```

필드 의미:

- `time`: 24시간 형식의 기준 시간
- `timeString`: 영어 원문 안에서 볼드 처리할 시간 표현
- `timeString_ko`: 한국어 번역문 안에서 볼드 처리할 시간 표현
- `quote`: 영어 원문
- `quote_ko`: 한국어 번역문
- `title`: 작품명
- `author`: 저자
- `status`: `ready` 또는 `missing`

`timeString_ko`는 반드시 `quote_ko` 안에 실제로 들어 있는 문자열이어야 한국어 모드에서 볼드 처리가 됩니다.

## Missing Times

현재 실제 quote를 찾지 못한 시간은 8개이며, `status: "missing"`으로 남겨두었습니다.

```text
06:07
06:18
08:21
10:28
11:46
12:31
13:36
18:44
```

이 시간대에는 앱이 가장 가까운 사용 가능한 quote를 표시합니다.

## Local Preview

브라우저에서 바로 확인하려면 로컬 정적 서버를 띄웁니다.

```bash
python3 -m http.server 8010
```

그 다음 아래 주소로 접속합니다.

```text
http://localhost:8010/
```

## Deploy

이 repo는 GitHub Pages용 workflow를 포함합니다.

1. 변경사항을 커밋합니다.

```bash
git add README.md data.json script.js index.html styles.css .gitignore
git commit -m "Update Korean author clock"
```

2. `main` 브랜치로 push합니다.

```bash
git push -u origin main
```

3. GitHub repo에서 Pages 설정을 확인합니다.

```text
Settings -> Pages -> Source: GitHub Actions
```

push 후 `Actions` 탭에서 Pages workflow가 성공하면 live site에 반영됩니다.

## Notes

- `.DS_Store`는 macOS가 자동으로 만드는 파일입니다.
- `.gitignore`에 있어도 이미 git이 추적 중이면 수정 파일로 계속 뜹니다.
- repo에서 추적을 끊으려면 아래 명령을 한 번 실행한 뒤 커밋하면 됩니다.

```bash
git rm --cached .DS_Store
```

이 명령은 로컬 파일을 지우지 않고 git 추적만 해제합니다.

## Credits

This project is based on the open-source Author Clock idea and quote datasets from:

- https://github.com/ambercaravalho/open-author-clock
- https://github.com/JohsEnevoldsen/literature-clock
- https://github.com/elegantalchemist/literaryclock

