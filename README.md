# Cursor Rules Composer
- Cursor v2.2.9 동작 확인함

## 개요
- 이 도구는 리포즈토리의 아키텍처를 분석해, 해당 도구에 맞춘 Cursor Rules 초기 비전을 자동 생성하는 유틸리티이다.
- 사용중인 리포지토리에 아직 .cursor/rules가 없을 때 사용하면 효과적이다.
- 리포지토리 내부 코드를 기반으로 구조를 추론하기 때문에 완전히 신규로 생성된 프로젝트에는 적합하지 않는다.
- 새 프로젝트일 경우, [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)등에 공개된 기본 템플릿을 참고하는 것을 추천한다.

## Cursor rules 활용 포인트
- 이 도구가 생성한 Rule(룰)은 최종 완성본이 아니다. 프로젝트 작업을 진행하며 AI가 제안하는 코드패턴과 실제 개발 흐름에 맞춰 지속적으로 튜닝하며 개선해 나가는 것을 추천한다.

## 사용법 

### 설치
```bash
git clone https://github.com/gaebalai/cursor-rules-composer.git
cp -r cursor-rules-composer/.cursor ~/your-repository/
```

### 실행 
추론 능력이 높은 모델(예: Claude 4.5 Sonnet, GPT-5.1등)을 사용해 실행하는 것을 추천한다.
1. Plan 모드에서 계획 수립
   - `/cursor-rules-composer/init`
2. AI가 프로젝트 구조를 분석하면서 질문할 수 있으니 필요한 답을 입력한다.
3. Plan 실행
   - build
4. 생성된 .cursor/rules파일을 확인하고, 명확히 잘못된 부분이 보이면 Cursor에게 수정요청을 한다.

## 라이선스
이 프로젝트는 [MIT License](LICENSE) 하에 공개되어 있다.
