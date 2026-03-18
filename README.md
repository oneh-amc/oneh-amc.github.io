# 원헬스동물의료센터 블로그

AI 검색 최적화 블로그 사이트입니다.

## 배포 방법 (GitHub Pages)

1. GitHub에서 새 저장소 생성 (예: `onehealth-amc.github.io`)
2. 이 폴더의 모든 파일을 저장소에 업로드
3. Settings → Pages → Source를 `main` 브랜치로 설정
4. 몇 분 후 `https://onehealth-amc.github.io/` 에서 접속 가능

## 파일 구조

```
onehealth-blog/
├── index.html          # 메인 페이지 (프롤로그)
├── css/style.css       # 공통 스타일시트
├── pages/
│   ├── hospital.html   # 병원 안내
│   ├── pet-health.html # 반려동물정보
│   ├── basic-info.html # 기본정보
│   └── cases.html      # 진료케이스
├── robots.txt          # 검색엔진/AI 크롤러 허용 설정
├── sitemap.xml         # 사이트맵
├── llms.txt            # AI 검색엔진용 병원 정보 요약
└── .nojekyll           # GitHub Pages Jekyll 비활성화
```

## AI 검색 최적화 포인트

- Schema.org 구조화 데이터 (VeterinaryHospital, FAQPage, MedicalWebPage)
- llms.txt 파일로 AI 크롤러에 병원 정보 직접 제공
- robots.txt에 GPTBot, ClaudeBot, PerplexityBot 등 AI 크롤러 명시적 허용
- 시맨틱 HTML5 구조
- Open Graph 메타 태그
