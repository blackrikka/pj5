# pj5 — 서브컬처 오픈월드 3D 액션 RPG

Unity 6 LTS (URP) 기반, 모바일(iOS/Android) + PC 크로스플랫폼, 가챠/라이브 서비스형 오픈월드 액션 RPG.

## 리포지토리 구성
| 경로 | 내용 |
|---|---|
| `client/` | Unity 프로젝트 |
| `server/` | .NET 10 + Orleans 서버 |
| `shared/` | 클라·서버 공용 C# (프로토콜, 공식, 테이블 모델) |
| `tools/` | TableGen, 베이커, 봇, 빌드 스크립트 |
| `data/` | 기획 테이블 원본(xlsx)과 내보낸 JSON |
| `art-source/` | 아트 원본(PSD/PNG, 생성 원본, 프롬프트). LFS, 락 대상 |
| `docs/` | 설계 문서 |

## 문서
1. [프로젝트 구조와 규칙](docs/01-project-structure.md)
2. [클라이언트 아키텍처](docs/02-client-architecture.md)
3. [월드 스트리밍](docs/03-world-streaming.md)
4. [서버 아키텍처](docs/04-server-architecture.md)
5. [라이브 운영과 콘텐츠 파이프라인](docs/05-live-ops-and-content-pipeline.md)
6. [로드맵, 위험, 미결 사항](docs/06-roadmap.md)
7. [리소스 제작 파이프라인](docs/07-asset-pipeline.md)

## 시작하기 (Phase 0 이후 갱신)
- Git LFS 설치 후 `git lfs install` 실행
- Unity Hub에서 `client/ProjectSettings/ProjectVersion.txt`에 적힌 버전 설치
- 서버: .NET 10 SDK, Docker (로컬 Postgres와 Redis는 `server/deploy/docker-compose.yml`)

## 기여 규칙
트렁크 기반 개발, 짧은 수명의 feature 브랜치, PR 승인 1명 이상과 CODEOWNERS 승인 필요. 자세한 내용은 docs/01을 보세요.
