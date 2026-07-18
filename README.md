# 텐트 번호 추첨기

React + Vite + Tailwind로 만든 번호 추첨 앱입니다.

## 로컬 실행

```bash
npm install
npm run dev
```

## 배포 (GitHub Pages — GitHub에만 올려서 바로 사용)

이 프로젝트에는 `.github/workflows/deploy.yml`이 포함되어 있어서, GitHub에만 올리면 자동으로 빌드되고 배포됩니다.

1. 이 폴더 전체(숨김 폴더 `.github` 포함)를 GitHub 저장소에 업로드/커밋합니다.
2. 저장소 **Settings → Pages** 로 이동
3. **Build and deployment → Source** 를 **GitHub Actions** 로 선택
4. 저장소 상단 **Actions** 탭에서 워크플로가 자동 실행되는 것을 확인 (초록 체크가 뜨면 완료)
5. 완료되면 `https://사용자명.github.io/저장소이름/` 링크로 접속 가능

이후 파일을 수정하고 다시 업로드(커밋)할 때마다 자동으로 재배포됩니다.

## 배포 (Vercel 예시)

1. 이 폴더 전체를 GitHub 저장소에 업로드합니다.
2. [vercel.com](https://vercel.com) 에서 New Project → 방금 만든 GitHub 저장소 선택
3. Framework Preset: **Vite** (자동 감지됨)
4. Build Command: `npm run build`, Output Directory: `dist` (자동 설정됨)
5. Deploy 클릭 → 몇 분 뒤 `https://프로젝트명.vercel.app` 링크 생성

## 배포 (Netlify 예시)

1. GitHub 저장소 업로드 후 [netlify.com](https://netlify.com) 에서 New site from Git
2. Build Command: `npm run build`, Publish directory: `dist`
3. Deploy
