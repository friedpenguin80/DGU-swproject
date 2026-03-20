# 📸 My Photo Diary

> **Flask 기반 사진 공유 & 메시징 웹 애플리케이션**

사용자가 사진을 업로드하고, 태그를 달아 공유하며, 다른 사용자와 실시간으로 메시지를 주고받을 수 있는 소셜 포토 다이어리 서비스입니다.


2024 소공설 프로젝트

---

### [🎬 시연유튜브 영상(클릭)](https://www.youtube.com/watch?v=5SUFMvaTISk)

## ✨ 주요 기능

| 기능                           | 설명                                                                  |
| ------------------------------ | --------------------------------------------------------------------- |
| 🔐**회원가입 / 로그인**  | 이메일 기반 인증, 비밀번호 해싱(`pbkdf2:sha256`) 적용               |
| 📷**사진 업로드**        | `png`, `jpg`, `jpeg`, `gif` 형식 지원, 설명 및 태그 추가 가능 |
| ✏️**사진 편집 / 삭제** | 본인이 업로드한 사진의 설명·태그 수정 및 삭제                        |
| 🔍**태그 검색**          | 태그 키워드로 사진 검색                                               |
| 💬**실시간 메시징**      | 사용자 간 1:1 메시지 전송, 대화 목록 조회, 메시지 삭제                |
| 👥**사용자 목록**        | 전체 가입 사용자 목록 확인 (모달 팝업)                                |

---

## 🏗️ 기술 스택

| 구분                  | 기술                             |
| --------------------- | -------------------------------- |
| **Backend**     | Python, Flask                    |
| **Database**    | SQLite (SQLAlchemy ORM)          |
| **Migration**   | Flask-Migrate (Alembic)          |
| **Frontend**    | HTML5, CSS3, JavaScript (jQuery) |
| **UI Template** | HTML5 UP – Verti                |
| **Icons**       | Font Awesome 5                   |
| **Fonts**       | Google Fonts (Pacifico)          |

---

## 📁 프로젝트 구조

```
swproject/
├── routes.py          # Flask 앱 설정, 모델 정의, 라우트 (메인 서버)
├── db.py              # 데이터베이스 초기화 스크립트
├── migrate.py         # DB 마이그레이션 스크립트
├── env.py             # Alembic 환경 설정
├── templates/         # Jinja2 HTML 템플릿
│   ├── base.html          # 공통 레이아웃
│   ├── index.html         # 메인 랜딩 페이지
│   ├── signin.html        # 로그인 페이지
│   ├── signup.html        # 회원가입 페이지
│   ├── welcome.html       # 메인 대시보드 (사진 갤러리 + 메시징)
│   ├── upload.html        # 사진 업로드 페이지
│   ├── edit_photo.html    # 사진 편집 페이지
│   └── search_results.html # 검색 결과 페이지
├── static/
│   ├── css/               # 스타일시트 (main.css, Font Awesome)
│   ├── js/                # JavaScript (jQuery, 커스텀 스크립트)
│   ├── images/            # 정적 이미지 리소스
│   ├── uploads/           # 사용자 업로드 사진 저장소
│   ├── sass/              # SASS 소스 파일
│   └── webfonts/          # 웹폰트 파일
├── migrations/            # Alembic 마이그레이션 파일
├── instance/              # SQLite DB 파일
└── LICENSE.txt            # 라이선스 (CCA 3.0)
```

---

## 🗄️ 데이터베이스 모델

### User

| 컬럼         | 타입         | 설명                 |
| ------------ | ------------ | -------------------- |
| `id`       | Integer (PK) | 사용자 고유 ID       |
| `username` | String(100)  | 사용자 이름 (Unique) |
| `email`    | String(120)  | 이메일 주소 (Unique) |
| `password` | String(100)  | 해싱된 비밀번호      |

### Photo

| 컬럼            | 타입         | 설명          |
| --------------- | ------------ | ------------- |
| `id`          | Integer (PK) | 사진 고유 ID  |
| `image_file`  | String(20)   | 파일명        |
| `description` | String(500)  | 사진 설명     |
| `tags`        | String(200)  | 태그 (검색용) |
| `user_id`     | Integer      | 업로더 ID     |

### Message

| 컬럼            | 타입         | 설명           |
| --------------- | ------------ | -------------- |
| `id`          | Integer (PK) | 메시지 고유 ID |
| `sender_id`   | Integer (FK) | 발신자 ID      |
| `receiver_id` | Integer (FK) | 수신자 ID      |
| `content`     | String(500)  | 메시지 내용    |
| `timestamp`   | DateTime     | 전송 시각      |

> 💡 `User`와 `Message`는 `site.db`에, `Photo`는 별도의 `photos.db`에 저장됩니다.

---

## 🌐 API 엔드포인트

| Method       | Endpoint                     | 설명                    | 인증 |
| ------------ | ---------------------------- | ----------------------- | ---- |
| `GET`      | `/`                        | 메인 랜딩 페이지        | ❌   |
| `GET/POST` | `/signin`                  | 로그인                  | ❌   |
| `GET/POST` | `/signup`                  | 회원가입                | ❌   |
| `GET`      | `/welcome`                 | 메인 대시보드           | ✅   |
| `GET/POST` | `/upload`                  | 사진 업로드             | ✅   |
| `POST`     | `/delete_photo/<id>`       | 사진 삭제               | ✅   |
| `GET/POST` | `/edit_photo/<id>`         | 사진 편집               | ✅   |
| `POST`     | `/search`                  | 태그 검색               | ✅   |
| `GET`      | `/search/<keyword>`        | 검색 결과 표시          | ✅   |
| `POST`     | `/send_message`            | 메시지 전송 (JSON)      | ✅   |
| `DELETE`   | `/delete_message/<id>`     | 메시지 삭제             | ✅   |
| `GET`      | `/get_messages/<username>` | 대화 내역 조회          | ✅   |
| `GET`      | `/get_conversations`       | 대화 목록 조회          | ✅   |
| `GET`      | `/user_list`               | 전체 사용자 목록 (JSON) | ❌   |
| `POST`     | `/logout`                  | 로그아웃                | ❌   |

---

## 🚀 실행 방법

### 1. 의존성 설치

```bash
pip install flask flask-sqlalchemy flask-migrate werkzeug
```

### 2. 데이터베이스 초기화

```bash
python db.py
```

### 3. 서버 실행

```bash
python routes.py
```

서버가 `http://127.0.0.1:5000`에서 실행됩니다.

---

## 📝 사용 흐름

1. **회원가입** → `/signup`에서 이름, 이메일, 비밀번호 입력
2. **로그인** → `/signin`에서 이메일, 비밀번호로 로그인
3. **메인 대시보드** → 업로드된 사진 갤러리 확인, 사용자 목록에서 메시지 전송
4. **사진 업로드** → `Upload` 버튼으로 사진 + 설명 + 태그 업로드
5. **검색** → 태그 기반으로 사진 검색
6. **메시징** → 사용자 클릭 후 1:1 메시지 전송/조회/삭제

---

## 📄 라이선스

이 프로젝트의 UI 템플릿은 [HTML5 UP](https://html5up.net)의 **Verti** 테마를 기반으로 하며, [CCA 3.0 라이선스](https://html5up.net/license) 하에 사용되었습니다.
