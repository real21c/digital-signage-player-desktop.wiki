# Digital Signage Player (Desktop)

디스플레이(모니터)에 콘텐츠를 재생하는 **Windows용 디지털 사이니지 플레이어**입니다.
학교, 매장, 엘리베이터, 버스·지하철역, 옥외 LED 전광판 등 상시 운영되는 디스플레이 환경을 위해 만들어졌습니다.

Delphi(VCL)로 개발되었으며, 브라우저를 키오스크 모드로 띄워 웹서버의 콘텐츠(jpg, mp4)를 전체화면으로 재생하고, 서버와 통신하며 예약 재생·원격 제어·예약 종료를 수행합니다.

> Windows desktop digital signage player — launches a browser in kiosk mode, keeps it on top, and handles scheduled content & power-off via server polling. Built with Delphi (VCL).

## 문서 목차

| 페이지 | 내용 |
|---|---|
| [동작 개요](동작-개요) | 아키텍처와 역할 분담 (키오스크 관리자 개념) |
| [주요 기능](주요-기능) | 키오스크 실행, TopMost 유지, 워치독, 원격 제어 등 |
| [서버 통신 프로토콜](서버-통신-프로토콜) | 상태 폴링 API, 응답 형식, 상태 코드, 완료 보고 |
| [설정 및 로그](설정-및-로그) | 설정 파일(INI) 구조와 로그 파일 위치 |
| [사용 방법](사용-방법) | 설치 후 최초 설정과 운영 방법 |
| [빌드 가이드](빌드-가이드) | Delphi 12 빌드 방법과 프로젝트 구성 |
| [소스 구조](소스-구조) | 유닛별 역할과 주요 함수 설명 |

## 요약

- **콘텐츠 재생** — 웹서버가 장치 ID별 페이지를 제공하고, 예약된 시간에 맞는 콘텐츠(jpg, mp4)를 내려줍니다.
- **전원 켜기** — 프로그램이 아닌 PC의 CMOS(BIOS) 예약 부팅으로 처리합니다.
- **전원 끄기** — 서버가 지시하면 이 프로그램이 카운트다운 후 Windows를 종료합니다.

## 제작

**Display Console** © Dongmin Kim (now100k studio) · [real21c@gmail.com](mailto:real21c@gmail.com)
