# MovieBOGGA

날짜를 고르면 그날의 박스오피스를 볼 수 있습니다. 순위표에서 영화를 선택하면 포스터와 예고편, 상세 정보가 열리고 별점과 리뷰를 남길 수 있습니다.

**React 19 · React Router · Vite · styled-components**　|　[웹 데모](https://movie-bogga.vercel.app/)

## 로컬 실행

```bash
npm ci
```

루트에 `.env.local` 파일을 만들고 사용할 API 키를 설정합니다.

```dotenv
VITE_KOBIS_API_KEY=
VITE_TMDB_API_KEY=
```

```bash
npm run dev
```

터미널에 표시된 주소에서 날짜를 선택하고 영화를 검색합니다. `VITE_` 변수는 클라이언트 번들에 포함되므로 공개가 허용된 값만 사용하세요.

## 화면과 데이터

| 경로 | 동작 | 구현 |
| --- | --- | --- |
| `/` | 일별 순위, 제목 검색과 정렬 | [RankingView](src/components/RankingView.jsx) |
| `/detail/:id` | 영화 정보, 포스터, 예고편과 리뷰 | [DetailView](src/components/DetailView.jsx) |
| `/review/:id` · `/review/:id/edit` | 별점과 리뷰 작성, 기존 리뷰 편집 | [ReviewForm](src/components/ReviewForm.jsx) |

[라우터](src/App.jsx)가 화면을 연결합니다. [KOBIS 요청 모듈](src/utils/api.js)은 일별 순위와 영화 상세 정보를 가져오고, 상세 화면은 TMDB에서 포스터와 영상을 찾습니다. 순위 조회가 실패하면 [예시 목록](src/data/mockMovies.js)이 보일 수 있습니다.

리뷰는 외부 MockAPI를 사용합니다. 로컬에서 실행해도 작성·수정·삭제 요청은 외부로 전송되므로 테스트용 데이터를 사용하세요.

## 변경 확인

`npm run lint`로 코드를 검사하고 `npm run build`로 빌드합니다. `npm run preview`에서 순위 → 상세 → 목록 이동을 확인합니다.
