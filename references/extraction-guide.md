# Meeting Notes Extraction Guide

## Action Item Indicators

### Explicit Indicators (Korean)
- "~하기로 했다", "~하기로 함", "~해야 한다"
- "~까지 완료", "~까지 마무리"
- "담당: ~", "담당자: ~"
- "액션 아이템", "할 일", "TODO"
- "~에게 요청", "~에게 전달"
- "다음 회의까지 ~"
- "~로 결정", "~로 진행"

### Explicit Indicators (English)
- "action item", "TODO", "follow up"
- "will do", "needs to", "should", "must"
- "by [date]", "deadline", "due"
- "assigned to", "owner", "responsible"

### Implicit Indicators
- Verbs suggesting future action: "확인", "검토", "공유", "수정", "보고", "준비", "조사", "정리"
- Decision statements implying follow-up: "~으로 가기로", "~방향으로 진행"
- Requests: "부탁드립니다", "해주세요", "진행해주세요"

## Priority Detection

### High Priority Signals
- "긴급", "급한", "ASAP", "즉시", "오늘 중으로", "바로"
- "중요", "critical", "blocker", "must"
- Short deadlines (today, tomorrow, this week)

### Medium Priority Signals
- "이번 주", "다음 회의 전까지", "곧"
- Standard action items without urgency markers

### Low Priority Signals
- "시간 될 때", "여유 있을 때", "나중에", "참고로"
- "검토해보면 좋겠다", "고려해볼 만한"

## Deadline Extraction Patterns

- Explicit dates: "1월 15일까지", "다음 주 월요일", "이번 금요일"
- Relative dates: "내일까지", "3일 이내", "이번 주 내로"
- Meeting-relative: "다음 회의까지", "다음 스프린트"
- Vague: "빠른 시일 내에", "조만간" → mark as "TBD"

## Assignee Extraction

- Direct naming: "김철수 님이", "철수가", "디자인팀에서"
- Role-based: "PM이", "백엔드 개발자가", "마케팅팀"
- Self-assignment: "제가 하겠습니다", "내가 할게"
- Delegation: "~에게 부탁", "~한테 요청"
