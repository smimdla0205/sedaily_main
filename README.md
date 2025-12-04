# 서울경제 AI

서울경제신문의 AI 기반 뉴스 분석 플랫폼입니다.  
Flutter 웹으로 구현되었으며, 실시간 이슈 분석 및 시각화 기능을 제공합니다.

 **배포 URL**: [https://sedaily.ai/](https://sedaily.ai/)

## 주요 기능

- **Issue Flow** - 시간에 따른 이슈 흐름 분석 및 트렌드 추적
- **Issue Map** - 키워드 간 연관관계를 네트워크 그래프로 시각화
- **News Chat** - AI 기반 대화형 뉴스 검색 및 요약
- **Today Keyword** - 오늘의 핵심 키워드 분석
- **BigKinds** - 빅카인즈 뉴스 데이터 검색 및 분석

## 기술 스택

- **Frontend**: Flutter Web 3.8.0
- **상태관리**: Provider + GetIt (DI)
- **라우팅**: GoRouter
- **네트워킹**: Dio + Retrofit
- **아키텍처**: Clean Architecture (3-Layer)
- **시각화**: fl_chart, force_directed_graph
