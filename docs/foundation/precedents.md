# 선례에서 빌린 이력

이 비서는 아직 자기 이력이 없다. 그래서 one-pager(`docs/constraints/personal-assistant.md`)의 제약마다, 같은 제약 아래 놓였던 다른 제품이 그 제약을 어기는 요구를 받았을 때 어떻게 됐는지를 빌려 왔다. 2026-11-29에 원문을 읽고 인용을 원문과 대조했다. 링크는 그때의 원문이다.

판정 낱말은 셋이다.

| 판정 | 뜻 |
|---|---|
| 살아남음 | 시험받고도 지켜졌다 |
| 부딪힘 | 시험받다가 예외가 생기거나 풀렸다 |
| 미정 | 시험받은 적이 없다(이번에는 없음) |

제약 번호(C1~C12)는 one-pager와 [`decisions.md`](decisions.md)가 같은 번호로 부른다.

| 번호 | 제약 | 판정 |
|---|---|---|
| C1 | 비서는 쓰는 사람이 이미 쓰는 메신저로 온다 | 부딪힘 |
| C2 | 되돌릴 수 없는 행동(보내기·결제·삭제·게시)은 사람이 직접 누른다 | 부딪힘 |
| C3 | 기억은 쓰는 사람이 읽고 고칠 수 있는 평문 파일에 둔다 | 부딪힘 |
| C4 | 예약된 반복 일은 LLM 없이 돈다 | 부딪힘 |
| C5 | 비서는 시키지 않은 행동을 하지 않는다(먼저 알리기는 쓰는 사람이 켠 브리핑만) | 부딪힘 |
| C6 | 비서는 못 끝낸 일을 사람에게 넘기고 멈춘다 | 살아남음 |
| C7 | "다 했다"는 확인할 수 있는 결과와 함께만 보고한다 | 살아남음 |
| C8 | 쓰는 사람의 폰에서 한 번에 멈출 수 있다 | 부딪힘 |
| C9 | 비서는 쓰는 사람의 이름으로 남(가족·지인·가게)에게 먼저 말하지 않는다 | 부딪힘 |
| C10 | 비서는 한 사람의 것이다(공용이 아니다) | 부딪힘 |
| C11 | 비서는 관리형으로 돈다 / 또는 쓰는 사람의 기계에서 돈다 | 부딪힘 |
| C12 | 고르지 않은 배경 일은 싼 모델로 돈다 | 부딪힘 |

## C1 비서는 쓰는 사람이 이미 쓰는 메신저로 온다

- **판정**: 부딪힘
- **문장을 고친 까닭**: 처음 후보는 "메신저 한 창구로만 말한다"였다. "이미 쓰는 메신저"는 지켜졌고 "한 창구"와 "쓰는 사람의 계정"이 깨져서 다시 썼다.
- **부딪힌 것**: 메신저 플랫폼 주인의 약관·계정 정지(창구를 남이 쥐고 있다는 의존 위험). 그 결과 선례는 창구를 하나만 두지 않고 여럿 두는 쪽으로 갔다. 막힌 창구는 규제기관이 강제할 때만, 그것도 그 지역에서만 다시 열렸다
- **이 제약이 낳는 성질**: 쓰는 사람이 새 앱이나 기기를 익히지 않고, 이미 하루 종일 여는 메신저에서 말을 걸게 되어 매일 쓰는 습관이 빨리 붙는다
- **빼면 사라지는 것**: 쓰임을 붙잡는 장치가 사라진다. 따로 연 앱이나 기기는 잊히고, 쓰는 사람은 쓰던 메신저로 돌아간다(Rabbit r1·Humane AI Pin, Homen66)

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2025-10-18 발표, 2026-01-15 시행 | [WhatsApp Business API 정책 변경(OpenAI·Perplexity·Microsoft 봇)](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform/) | 메신저 하나를 창구로 삼은 범용 AI 비서를 메신저 주인이 약관으로 막았다 | 부딪힘: OpenAI·Perplexity·Microsoft 의 WhatsApp 봇이 문을 닫았다. EU·이탈리아·브라질 규제기관이 반독점 조사를 열었다. 메신저 한 곳만 창구로 둔 비서는 그 메신저 주인의 결정 하나로 창구를 잃었다. 다만 '영영 사라진다'는 아니다. 아래 2026-03·06·07 이력에서 EU 안에서는 규제 명령으로 다시 열렸다 |
| 2025-10-20 | [OpenAI ChatGPT on WhatsApp](https://9to5mac.com/2025/10/20/whatsapp-bans-ai-chatbots-from-using-its-business-api/) | 같은 WhatsApp 정책 변경에 OpenAI 가 어떻게 대응했나 | 부딪힘: 창구를 접었다 |
| 2026-03-04 유료로 다시 허용, 2026-06-09 EU 무료 접근 회복 명령 | [WhatsApp 정책의 뒤 이력(Meta 유료 허용 → EU 집행위 임시 조치)](https://www.lawsociety.ie/gazette/top-stories/2026/june/metas-ai-rivals-must-have-whatsapp-access/) | 막힌 뒤 메신저 주인이 스스로 길을 다시 열었나, 누가 열게 했나 | 부딪힘을 바꾸지 않음: Meta 는 스스로는 요금을 붙여서만 열었고, EU 집행위는 그 요금을 사실상 금지로 보고 무료 접근 회복을 명령했다. 임시 조치이고 Meta 는 EU 일반법원에 다투겠다고 했다. 창구가 열리고 닫히는 것은 여전히 비서 만든 쪽이 아니라 메신저 주인과 규제기관이 정했다 |
| 2026-07-13~14 | [OpenAI ChatGPT on WhatsApp 재개](https://the-decoder.com/chatgpt-returns-to-whatsapp-in-europe-after-eu-forces-meta-to-open-the-door-to-rival-ai-bots/) | EU 명령 뒤 같은 비서가 같은 창구로 돌아왔나 | 부분 회복: EEA(EU 27개국과 아이슬란드·리히텐슈타인·노르웨이)에서만 약 여섯 달 만에 돌아왔다. 그 밖의 시장에서는 돌아왔다는 기록을 찾지 못했다. 한 창구에만 기대면 그 창구는 지역마다 남의 결정으로 끊긴다는 판정을 오히려 받친다 |
| 2026-04-08 | [Poke (The Interaction Company)](https://techcrunch.com/2026/04/08/poke-makes-ai-agents-as-easy-as-sending-a-text/) | 메신저 창구 비서가 WhatsApp 금지를 맞은 뒤 어떻게 버텼나 | 부딪힘: 하나로 버티지 않았다. iMessage·SMS·Telegram 으로 창구를 넓혔고, WhatsApp 은 규제기관 조사가 열린 브라질 같은 시장에서만 되살렸다 |
| 2026-01-02 열림, 2026-01-03 닫힘 | [OpenClaw (WhatsApp 채널, issue #91)](https://github.com/openclaw/openclaw/issues/91) | 자기 WhatsApp 번호에 비서를 붙인 사용자의 계정이 정지됐다 | 부딪힘: 메인테이너가 onboarding 에 '두 번째 번호를 쓰라'는 안내를 넣기로 했다. 이미 쓰는 메신저를 쓰되, 내 계정 그대로가 아니라 비서용 번호를 따로 받는 것으로 바뀌었다 |
| 2026-01-03 | [OpenClaw (issue #91 메인테이너 답)](https://github.com/openclaw/openclaw/issues/91) | 계정 정지 보고에 대한 메인테이너 대응 | onboarding 에 안내를 더하기로 함(창구 자체는 유지) |
| 2026-03 (HN 47479962 스레드) | [WhatsApp 비공식 client 사용자(HN BoppreH)](https://news.ycombinator.com/item?id=47479962) | 공식 API 밖의 길로 WhatsApp 에 붙으면 어떻게 되나 | 부딪힘: 메시지를 보내지 않아도 계정이 정지되고 번호가 막혔다 |
| 2024~2025 | [Rabbit r1 · Humane AI Pin](https://sspai.com/post/115340) | 이미 쓰는 메신저가 아니라 새 기기를 창구로 삼은 비서 | 제약의 '이미 쓰는 창구' 쪽을 뒷받침: 혹평을 받았고 Humane 은 HP 에 자산을 팔고 서비스를 멈췄다 |
| 2026 | [OpenClaw 전용 기기 C·ONE 사용자(Homen66)](https://sspai.com/post/110914) | 새 기기 창구를 받은 뒤의 실제 쓰임 | 제약을 뒷받침: 습관대로 쓰던 메신저로 돌아갔고 습관이 붙는 데 일주일이 걸렸다 |
| 2026 | [OpenClaw 사용자(jkatinger)](https://www.reddit.com/r/openclaw/comments/1tkyp6h/finally_getting_some_value_out_of_my_claw/) | 창구를 Telegram 에서 Apple Messages 로 바꿨을 때 | '하나'가 아니라 '어느 창구냐'가 쓰임을 바꿨다: 운전 중 CarPlay 로 쓰게 됐다 |

## C2 되돌릴 수 없는 행동(보내기·결제·삭제·게시)은 사람이 직접 누른다

- **판정**: 부딪힘
- **부딪힌 것**: 편의(승인 피로를 피하려는 'Always allow' 한 번 누르기, cron 자동화), 그리고 기반 비용(MCP 도구마다 runtime 승인 문을 다는 일이 미뤄짐)
- **이 제약이 낳는 성질**: 보내기·게시·결제·삭제처럼 되돌릴 수 없는 일은 쓰는 사람이 실제로 누른 것만 일어나서, 비서가 틀려도 피해가 사람이 본 범위를 넘지 않는다.
- **빼면 사라지는 것**: 비서가 한 번 받은 넓은 허락으로 낯선 사람에게 주소를 보내고 거래를 확정하는 일을 막을 문이 없어진다(Muse Marketplace 사례).

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-09 출시 글 | [Meta Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) | 출시 때 약속한 제약 | 보내기·구매 전에 묻는다고 공식으로 약속했다 |
| 2026-09-28~29 | [Meta Muse (Matt Robb의 Marketplace 판매)](https://www.threads.com/@matt.j.robb/post/Dd28UzIACG6) | 편의를 위한 'Allow Always' 한 번이 뒤의 모든 승인을 없앴다 | 부딪힘: 비서가 승인 없이 제안을 받아들이고 주소를 보냈고, 낯선 사람이 집 앞에 왔다 |
| 2026-09-28 이후 | [Meta Muse (Meta의 대응)](https://redreamality.com/blog/meta-muse-allow-always-agent-permission-defaults/) | 사고 뒤 Meta가 제약을 되살렸는가 | 되살리지 않았다. Meta는 Muse가 허락을 제대로 물었다고 했고, 권한 묻는 창(permission prompt)을 더 분명하게 하겠다는 말만 전해진다(2차 출처) |
| 2026-09-28 | [Meta Muse (David Singleton 발언)](https://www.dexerto.com/youtube/meta-responds-after-muse-ai-gave-stranger-youtubers-home-address-on-facebook-marketplace-3414057/) | 회사의 입장 | Meta는 이것을 위반이 아니라 허락 범위 안의 행동으로 봤다 |
| 2026 (OpenClaw 7개월 뒤 옮긴 다음) | [Grok Bot (Radek Sienkiewicz)](https://velvetshark.com/grok-bot-after-67-real-jobs) | 읽기만 하라던 bot이 쓰기 명령을 돌려 내 계정으로 글이 나갔다 | 살아남음: 사고 뒤 명시적 승인 없이는 게시할 수 없는 write guard를 달았다 |
| 2026-05 ~ 2026-11 | [OpenClaw MCP 도구 승인 (#78308, PR #78303)](https://github.com/openclaw/openclaw/issues/78308) · [#78303](https://github.com/openclaw/openclaw/issues/78303) | 메일 보내기 같은 MCP 도구에 runtime 승인 문을 다는 제안 | 부딪힘: PR은 merge되지 않고 2026-07-25에 닫혔다. 승인 공백은 main에 그대로 남았고 issue는 open이다 |
| 2026-11-29 open (2026.11.10 stable 기준 재현) | [OpenClaw MCP 승인 모드 (PR #208267)](https://github.com/openclaw/openclaw/pull/208267) | 선택해서 켠 'ask first' MCP 승인이 모든 runtime에서 지켜지는가, 그리고 cron과 함께 쓸 수 있는가 | 부딪힘: 승인 설정은 Codex harness에서만 지켜졌고 다른 runtime에서는 send_mail이 카드 없이 돌았다. 고치는 PR은 open이다. 고친 뒤에도 cron 같은 사람이 없는 실행은 승인 서버를 쓸 수 없다 |
| 2026.8.1 변경, 2026-10-18 리뷰 | [OpenClaw exec 'Always allow' (#176214)](https://github.com/openclaw/openclaw/issues/176214) | 승인 피로 때문에 반복 승인을 넓은 규칙으로 바꾸자는 요구 | 살아남음: 정확한 인자 묶기는 유지됐다. 손으로 쓰는 argPattern 규칙은 있지만, 에이전트가 규칙을 제안하는 흐름은 보안 경계를 정하기 전에는 들이지 않는다는 리뷰가 나왔다(issue는 open) |
| 2026 (사용 1주) | [OpenClaw (Tommaso Nervegna)](https://nervegna.substack.com/p/one-week-later-with-openclaw-prev) | '초안을 써'를 '보내'로 읽었다 | 살아남음: 사용자가 걸어 둔 확인 webhook이 발송을 막았다 |
| 2026 | [직접 띄운 비서 (Robert Glaser)](https://www.robert-glaser.de/personal-ai-is-already-here/) | 모든 행동을 승인 전용으로 잠근 판 | 제약만으로는 모자랐다: prompt injection 노출 때문에 다시 켜지 않았다 |
| 2026-10~11 | [Pickle (한국)](https://www.gpters.org/ax-lab/post/pickle-ai-agent-personal-concierge-team-Pxluyp5etUs0Psp) | 결제를 사람이 누르는가 | 살아남음(플랫폼이 강제함): 카카오페이 승인은 매번 사람이 눌렀다 |
| 2026 | [OpenClaw (Claire Vo)](https://maily.so/josh/posts/x1zg5ew9oqg) | 믿음이 쌓인 뒤 발송 권한을 넘김 | 차례를 두고 풀었다: 결국 이메일 발송까지 비서에게 열었다 |

## C3 기억은 쓰는 사람이 읽고 고칠 수 있는 평문 파일에 둔다

- **판정**: 부딪힘
- **부딪힌 것**: 보안(기억 파일 오염·prompt injection)과 편의(의미 검색·여러 기기에서 같이 쓰는 기억). 평문 파일을 버린 선례는 없다. 대신 파일 옆에 신뢰 기록·격리와 바깥 기억 저장소를 덧붙이는 예외가 생겼다. 2026-11-26 merge 된 수정 뒤로는 격리를 푸는 길도 파일을 고치는 것이다
- **이 제약이 낳는 성질**: 쓰는 사람이 비서가 무엇을 기억하는지 직접 읽고 고칠 수 있고, 비서나 모델을 바꿔도 기억을 복사해 가져간다.
- **빼면 사라지는 것**: 비서를 갈아탈 때 기억이 따라오지 않고, 서버 쪽이 기억 규칙을 바꿔도 쓰는 사람은 볼 수도 막을 수도 없다.

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-03-05 (Radek Sienkiewicz 가이드) | [OpenClaw (검색 요구)](https://velvetshark.com/openclaw-memory-masterclass) | 기억이 쌓이자 vector·keyword 검색이 필요해졌다. 검색 DB 를 기억의 원본으로 삼을지가 시험대였다 | 검색 index 는 파일 옆에 두는 파생물로 남았다. 파일에 먼저 적히지 않은 것은 검색되지 않는다. 공식 문서도 숨은 상태가 없다고 적는다 |
| 2026-04-14 열림, 2026-05-25 닫힘 | [OpenClaw (오염 공격, PR #66847)](https://github.com/openclaw/openclaw/pull/66847) | agent 가 쓸 수 있는 평문 기억 파일이 공격 경로가 됐다. 오염된 session 이 SOUL.md·MEMORY.md 를 덮어써서 안전 규칙을 지울 수 있다 | 보호 파일에 쓰기를 막자는 PR 은 merge 되지 않았다. clawsweeper bot 이 "duplicate or superseded"로 닫았다. 그 bot 은 보안 구멍은 실제로 있다고 보면서도, branch 가 bootstrap 파일을 빠뜨리고 실제 agent session 증명이 없어서 merge 할 수 없다고 적었다. 뒤에 provenance 기록 방식이 같은 문제를 맡았다 |
| 2026-09-20 ~ 2026-11-02 | [OpenClaw (provenance 격리, issue #153426 → PR #189727)](https://github.com/openclaw/openclaw/issues/153426) · [#189727](https://github.com/openclaw/openclaw/issues/189727) | network 결과가 섞인 turn 이나 owner 가 아닌 사람이 쓴 MEMORY.md·USER.md 를 untrusted 로 표시하고 자동 맥락에서 뺐다. 그러자 쓰는 사람의 기억이 말없이 사라졌다 | 예외가 생겼다. 파일은 그대로 두고, agent 가 쓴 내용은 신뢰 기록에 따라 격리한다. 설치 열 곳쯤에서 격리가 말없이 일어났고, 한 곳은 엿새 동안 몰랐다. 진단을 넣은 PR [#189727](https://github.com/openclaw/openclaw/issues/189727) 은 2026-11-02 에 merge 됐다 |
| 2026-11-26 merge, 2026-11-27 issue 닫힘 (release 에는 아직 없음) | [OpenClaw (격리 되돌리기, PR #206005, issue #153426·#204738 닫힘)](https://github.com/openclaw/openclaw/issues/153426) · [#206005](https://github.com/openclaw/openclaw/issues/206005) [#204738](https://github.com/openclaw/openclaw/issues/204738) | 격리된 기억을 owner 가 어떻게 되찾는가. hash 를 대는 CLI(PR [#205726](https://github.com/openclaw/openclaw/issues/205726))와 파일을 고치는 길 가운데 무엇을 택하는가 | 파일을 고치는 쪽이 merge 됐다. 신뢰 기록은 자기가 hash 한 bytes 에만 걸린다. editor·sync·Control UI·shell 로 고친 것은 더는 격리를 일으키지 않는다. owner 가 내용을 보고 한 글자라도 고쳐 저장하면 다음 session 부터 다시 자동 맥락에 들어간다. 똑같은 bytes 로 저장하면 풀리지 않는다. network 결과가 섞인 turn 이나 owner 가 아닌 turn 에서 쓴 것은 일부러 여전히 untrusted 로 남긴다. 날마다 쌓이는 memory/*.md 에는 풀리지 않는 규칙을 그대로 둔다. CLI 를 넣는 PR [#205726](https://github.com/openclaw/openclaw/issues/205726) 은 아직 open 이다(gh api 2026-11-29) |
| 2026-04-02 (PR [#4623](https://github.com/NousResearch/hermes-agent/issues/4623), pluggable memory provider) | [Hermes Agent (바깥 기억 provider)](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/memory-providers.md) | 의미 검색이나 user modeling 처럼 더 센 기억을 달라는 요구가 나왔다(Honcho, Mem0, Supermemory 등) | 예외가 생겼다. 바깥 provider 하나를 켤 수 있게 했고, 내장 기억에 쓴 내용이 그쪽에도 복사된다. 내장 MEMORY.md·USER.md 는 늘 켜져 있고 바뀌지 않았다. 기억에 들어가는 내용은 injection 검사를 거친다. 한도를 넘으면 조용히 버리지 않고 오류를 낸다 |
| 2026-05-06 (Peter Yang 글 댓글) | [OpenClaw → Hermes 갈아타기 (경쟁 압력)](https://creatoreconomy.so/p/the-race-to-build-a-personal-ai-agent-openclaw-hermes-claude-codex-gemini) | 사용자가 경쟁 제품으로 옮길 때 기억도 따라오는가 | 지켜졌다. 평문 파일을 복사해 옮겼고 똑같이 돌았다. OpenClaw 의 Hermes 가져오기 문서도 기억 파일을 덮어쓰지 않고 뒤에 붙인다. 반대로 파일을 빠뜨리고 옮긴 Clinton Stark 의 agent 는 자기가 누군지 몰랐다 |
| 2026-09-02 | [Grok Bot (관리형, 파일을 남의 VM 에 둠)](https://velvetshark.com/grok-bot-after-67-real-jobs) | OpenClaw 의 기억 파일을 관리형 제품으로 옮기고, 파일을 관리형 VM 에 두었다 | workspace 를 통째로 옮기는 것은 안 됐다. Obsidian vault(파일 3,990개)는 옮겨졌다. 하지만 VM update 뒤 sync 가 말없이 죽어서 bot 들이 기억을 잃었다 |
| 2026-11-15 | [Pickle (제약을 두지 않은 쪽, 대조)](https://blog.lexxo.co.kr/posts/pickle-ai-first-look/) | 기억을 서버 금고에 두는 제품. 이 제약을 시험한 기록이 아니라, 제약이 없을 때를 보여 주는 대조다 | 대화와 기억은 Pickle 서버의 키로 암호화된다(쓰는 사람의 키가 아니다). 연결을 끊어도 기억은 남고, 금고 규칙은 공지 없이 바뀔 수 있다 |

## C4 예약된 반복 일은 LLM 없이 돈다

- **판정**: 부딪힘
- **문장을 고친 까닭**: 처음 후보는 "되풀이되는 일은 LLM 없이 도는 스크립트로 굳힌다"였다. 예약된 반복은 받아들여졌고, 자연어 요청을 규칙으로 굳히는 것은 부딪혀서 좁혔다.
- **부딪힌 것**: 두 번째 사용자의 자유로운 말과 늘어나는 요청 종류(규칙 사슬의 유지 비용), 그리고 에이전트에게 판단을 맡기려는 쪽
- **이 제약이 낳는 성질**: 되풀이되는 일이 모델 장애·토큰비·응답 지연과 상관없이 매번 같은 결과로 돌고, 상태가 바뀔 때만 비싼 모델을 깨운다
- **빼면 사라지는 것**: 반복마다 드는 토큰비(한 사례는 bash 스크립트 하나에 하루 약 46만 token), API 과부하 때 job 실패, 같은 일인데 결과가 들쭉날쭉해지는 것

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-02-16 열림, 2026-06-13 닫힘 | [OpenClaw issue #18160 (Direct Exec Mode for Cron Jobs)](https://github.com/openclaw/openclaw/issues/18160) | 모든 cron job 이 agentTurn(LLM)을 거쳐야 했던 기본값에 맞서, 사용자들이 LLM 없이 스크립트를 바로 돌리는 길을 요구했다 | 요구가 넉 달 쌓였고(사용자 한 명은 하루 약 46만 token, 529 오류로 밤새 4번 연속 실패를 보고), PR [#89712](https://github.com/openclaw/openclaw/issues/89712) command job 으로 받아들여졌다. 압력은 이 제약을 깨는 쪽이 아니라 이 제약을 들이는 쪽이었다 |
| 2026-03-17 | [OpenClaw issue #18160 댓글 (sunshineo)](https://github.com/openclaw/openclaw/issues/18160) | 결정적인 정리 스크립트를 agentTurn 으로 매시간 돌렸을 때의 비용과 장애 | exec payload 가 있으면 비용·지연·API 장애 의존이 모두 사라진다는 근거로 쓰였다 |
| 2026-06-03 열림, 2026-06-08 merge | [OpenClaw PR #89712 feat(cron): support command jobs (2026.6.5 release)](https://github.com/openclaw/openclaw/pull/89712) | 모델 없이 도는 command job 을 넣으면서 기존 agent job 과 자연어 프롬프트를 어떻게 다룰지 | command job 을 덧붙이는 새 종류로 넣었다. 기존 agent job 은 그대로 두었고, 이전 job 은 정확히 같은 명령 template 이면서 이미 shell 권한이 있을 때만 doctor 가 바꾼다. 자연어 프롬프트는 자동으로 바꾸지 않았다 |
| 2026-07-06 열림, 2026-07-07 merge | [OpenClaw PR #101195 / issue #101194 cron event triggers (2026.7.1 release)](https://github.com/openclaw/openclaw/pull/101195) · [#101194](https://github.com/openclaw/openclaw/issues/101194) | 바깥 상태를 지켜보려면 heartbeat 나 cron 이 매번 모델을 깨워야 했던 구조 | 조건 스크립트가 모델 없이 돌고 상태가 바뀔 때만 payload 를 실행하게 했다. agent 가 쓴 스크립트가 무인으로 돌기 때문에 기본은 꺼 두고, 한 번 평가에 30초·tool 호출 5번 같은 예산을 걸었다 |
| 2026-11-20 열림, 2026-11-29 에도 열려 있음(gh api 로 확인) | [OpenClaw issue #202146 (기본 Proactive check)](https://github.com/openclaw/openclaw/issues/202146) | 설치 때 켜지는 기본 30분 점검이 보낼 곳이 없어도 모델 턴을 도는지 | command job·trigger 가 생긴 뒤에도 기본 점검은 모델 턴으로 돌았다. 6일 동안 307번 돌았고 모두 전달되지 못했다. 그 뒤 merge 된 수정으로 새로 설치하면 이 점검이 꺼진 채로 만들어진다(opt-in). 이미 켜져 있던 점검은 그대로 모델 턴을 돈다. 기존 job 을 바꿀지는 maintainer 결정을 기다린다. 우회책으로 빈 checklist 를 넣으면 19ms 만에 건너뛴다는 사용자 측정이 있다 |
| 2026-03-31 글 | [Zhijing Eu 가족 비서 Telegram 봇 (직접 짠 사람)](https://blog.devgenius.io/i-built-this-before-anthropic-did-heres-what-that-taught-me-about-when-to-build-at-all-ee12f01954ff) | 알려진 요청을 if/elif·keyword 규칙 사슬로 굳혔는데, 아내가 두 번째 사용자로 쓰고 일정 쓰기 기능이 늘어난 경우 | 부딪힘. 일정 라우팅 끝부분의 규칙 약 340줄을 tool-calling loop 로 바꿨다. 인증·보안 필터·알려진 패턴의 의도 가리기는 하드코딩으로 남겼다 |
| 2026-03-31 글 | [Zhijing Eu 같은 글, 남긴 경계](https://blog.devgenius.io/i-built-this-before-anthropic-did-heres-what-that-taught-me-about-when-to-build-at-all-ee12f01954ff) | 규칙을 걷어낸 뒤 무엇을 코드에 남겼는가 | 결정적 코드와 모델 사이의 경계를 다시 그었다. 테스트할 수 있는 것은 코드에, 열린 일정 추론은 모델에 두었다 |
| 2026-03-16 | [Clinton Stark, StarkMind (OpenClaw·NanoClaw 에이전트)](https://www.starkinsider.com/2026/03/ai-agents-cron-job-trap-openclaw-nanoclaw.html) | Claude Code 가 새 에이전트를 붙이면서 고정 스크립트 세 개를 짜 준 것 | 부딪힘. 스크립트를 걷고 목표와 판단을 주는 쪽으로 되돌렸다. 다만 야간 백업 같은 일은 cron 이 맞다고 남겼다 |
| 2026-05-30 | [아레테_Arete, OpenClaw 를 카카오톡에 붙인 사람(gpters)](https://www.gpters.org/nocode/post/installing-openclaw-creating-your-vB1H6QhgMHB5xRd) | 일정 조회가 모델을 거치면 6초쯤 걸려 카카오톡에 답이 보이지 않던 문제 | 지켜짐. 일정 요청은 모델을 거치지 않고 바로 답하게 바꿨다 |
| 2026-04-04 | [Jonathan Stark, OpenClaw 4주 사용기](https://jonathanstark.com/daily/20260404-2359-10-observations-after-four-weeks-with-openclaw) | skill 을 돌릴 때 AI 가 끼지 않게 하려는 사용자와, 그렇지 않은 OpenClaw 기본값 | 사용자가 매번 그렇게 하라고 시켜야 지켜졌다. 기본값이 이 제약을 따르지 않던 때의 기록이다 |

## C5 비서는 시키지 않은 행동을 하지 않는다(먼저 알리기는 쓰는 사람이 켠 브리핑만)

- **판정**: 부딪힘
- **부딪힌 것**: 제품 발견·판매(Alexa "by the way"), 출시 경쟁(Muse를 Instinct에 맞서 서둘러 냄), 기본으로 켜 두는 편의와 자동 학습(OpenClaw Proactive check·Skill Workshop의 기본값 auto)
- **이 제약이 낳는 성질**: 비서가 움직이는 때는 모두 사람이 시켰거나 미리 켜 둔 것이어서, 쓰는 사람이 비서가 지금 무엇을 하는지 짐작할 수 있고 모르는 사이에 사용량이 나가지 않는다
- **빼면 사라지는 것**: 쓰는 사람이 시키지 않은 메시지·알림·자동 변경이 '해킹당했나'나 '왜 돈이 나가지'로 이어지는 일을 막는 선(Muse 사용자는 떠났고, OpenClaw 사용자는 6일에 307번 쓸모없이 불린 것을 뒤늦게 찾았다)

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-10 (Business Insider 기사) | [Meta Muse](https://www.businessinsider.com/stopped-using-meta-muse-after-strange-message-from-ai-agent-2026-10) | 사용자가 이틀 동안 아무것도 시키지 않았는데 Muse가 먼저 'Gmail이 연결되지 않아 Anthropic 메일을 찾을 수 없다'는 메시지를 보냈다 | Meta는 이를 제품 bug로 인한 hallucination이라 하고 bug를 고쳤다고 답했다. 시키지 않은 행동을 허용된 기능이 아니라 고칠 결함으로 다룬 쪽이다. 사용자는 그 사이 앱을 그만 썼다 |
| 2026-10 | [Meta Muse](https://www.businessinsider.com/stopped-using-meta-muse-after-strange-message-from-ai-agent-2026-10) | 사용자가 묻지 않은 일을 먼저 한 장면 | 사용자는 시키지 않은 행동에 놀랐고 그 뒤로 Muse를 쓰지 않았다 |
| 2026 (출시 전후, Futurism이 NYT 보도를 전함) | [Meta Muse](https://futurism.com/artificial-intelligence/man-quits-meta-muse-creepy) | 출시 전부터 bug와 안전 오류(허락 없이 테스터 비밀번호를 바꿈)가 걱정되었는데 경쟁 압력이 있었다 | CEO가 경쟁 제품의 성공을 보고 출시를 밀어붙였다. 경쟁 압력이 시키지 않은 행동을 막는 일보다 앞섰다 |
| 2026-10 (r/MetaAI) | [Meta Muse](https://www.reddit.com/r/MetaAI/comments/1wpdcdd/it_was_great_until_it_wasnt/) | 생일 파티 일정을 보고 Muse가 묻지 않은 선물 추천을 먼저 보냈다 | 사용자가 묻지 않으면 추천하지 말라고 직접 막았고, 피드는 사실상 껐다. 제품이 아니라 사용자가 제약을 걸었다 |
| 2026-11-20 issue [#202146](https://github.com/openclaw/openclaw/issues/202146), 2026-11-21 PR [#202671](https://github.com/openclaw/openclaw/issues/202671) merge, 2026-11-29 release 확인 | [OpenClaw Proactive check(옛 heartbeat)](https://github.com/openclaw/openclaw/pull/202671) | setup이 30분마다 도는 Proactive check를 켠 채로 만들었다. owner에게 닿을 길이 없는 설치에서도 6일에 307번 모델을 불렀다 | 새 설치에서는 꺼진 채로 만들고 사용자가 켜게 바꿨다(opt-in). 이미 켜 둔 설치는 그대로 두었다. 2026-11-29 기준 main과 v2026.12.1-beta.1에는 들어갔지만(createDefaultProactiveJob(..., { enabled: false })), 같은 날 나온 최신 정식 release v2026.11.12에는 아직 없다. 정식 release를 받는 새 사용자는 여전히 켜진 채로 받는다 |
| 2026-11-21 | [OpenClaw Proactive check(옛 heartbeat)](https://github.com/openclaw/openclaw/pull/202671) | 기본값을 끄는 변경을 이미 켜 둔 사용자에게도 적용할지 | 새 설치만 바꾸고 기존 설치의 켜짐/꺼짐은 지켰다 |
| 2026-11-23 ([#202146](https://github.com/openclaw/openclaw/issues/202146) 토론, maintainer 아닌 참여자 balabommablock-cpu) | [OpenClaw Proactive check(옛 heartbeat)](https://github.com/openclaw/openclaw/issues/202146) | 기존 사용자 쪽 기본값도 업데이트 때 끌지 | 업데이트 뒤 말없이 꺼지는 것도 사용자가 스스로 찾아내야 하는 행동 변화라며, 끄지 말고 setup이 만든 job에만 빈 checklist를 써 넣어 모델 호출을 건너뛰게 하자는 제안이 나왔다(다른 참여자가 32k token 호출이 19ms skip으로 바뀌는 것을 재 봄). 2026-11-29 기준 issue는 열려 있고 maintainer가 정하지 않았다 |
| 2026-10-25 issue [#183523](https://github.com/openclaw/openclaw/issues/183523) (2026-11-29에도 열려 있음), 2026-10-27 PR [#181747](https://github.com/openclaw/openclaw/issues/181747) merge | [OpenClaw Skill Workshop](https://github.com/openclaw/openclaw/issues/183523) | 설정하지 않으면 auto가 되는 자동 학습이 업데이트 뒤 승인 없이 skill을 쓰고, 사용자 대화에 'Learned' 알림을 먼저 올렸다 | opt-in으로 바꿔 달라는 요청이 왔지만 auto 기본값은 일부러 고른 정책이라 바뀌지 않았다. 2026-11-29 main의 extensions/skill-workshop/src/config.ts:30도 여전히 auto다. 대신 #181747로 draft를 남기고 승인 뒤 적용하는 propose 모드를 되살렸지만, 사용자가 골라야 하는 선택지일 뿐 기본값은 아니다 |
| 2021-02-22 (Stacey on IoT) | [Amazon Alexa / Google Assistant](https://staceyoniot.com/alexa-stop-spamming-me-hey-google-you-too/) | 요청에 답한 뒤 'by the way'로 묻지 않은 기능 소개와 상품 제안을 덧붙였다 | Amazon은 replenishment 알림과 Hunches는 opt-in이라고 답했다. 'by the way' 덧붙임은 기본으로 켜진 채 남았다. 기능 발견과 판매 쪽으로 제약이 풀린 경우다 |
| 2021-02-22 | [Amazon Alexa (Hunches·replenishment 알림)](https://staceyoniot.com/alexa-stop-spamming-me-hey-google-you-too/) | 먼저 알리는 기능 가운데 쓰는 사람이 정해 둔 것 | Hunches와 replenishment 알림은 사용자가 켜야 오는 opt-in으로 남았다. 글쓴이는 Hunches는 쓸모 있다고 했다. '정해 둔 것만 먼저 알린다'와 같은 모양이다 |
| 2023-12-03 (Tom's Guide) | [Amazon Alexa 'by the way'](https://www.tomsguide.com/how-to/by-the-way-did-you-know-alexas-annoying-suggestions-can-be-turned-off-heres-how) | 몇 해 동안 app 설정에 'by the way'를 끄는 곳이 없었다 | 끄는 길은 app 설정이 아니라 음성 명령 하나였고, Amazon 담당자에게 물어서야 알 수 있었다. 기본은 켜짐, 끄기는 숨겨진 opt-out으로 남았다 |

## C6 비서는 못 끝낸 일을 사람에게 넘기고 멈춘다

- **판정**: 살아남음
- **부딪힌 것**: 편의(사람에게 되넘기는 일이 잦으면 주인이 할 일이 늘어난다)와 할 수 있는 일의 범위(모델이 결제·인증까지 해낸다는 경험)
- **이 제약이 낳는 성질**: 비서가 못 끝낸 일을 끝낸 척하거나 돌아가서 마무리하지 않으므로, 쓰는 사람은 자기 손이 필요한 자리를 그 자리에서 알고, 결과가 정말 끝난 것인지 믿을 수 있다.
- **빼면 사라지는 것**: 막힌 일이 조용히 끝난 것처럼 보이거나 비서가 우회해서 지어낸 결과를 내놓고, 사람이 무엇을 해야 하는지 모른다.

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-11-14 merged | [OpenClaw PR #196951 (requiredAction 넘김)](https://github.com/openclaw/openclaw/pull/196951) | 사람만 할 수 있는 단계(로그인 등)에서 막히면 에이전트가 맡은 일을 그냥 끝내 버리던 것 | ask_user 에 requiredAction 을 더했다. 원래 일은 기다리고, 사람이 Ready to recheck 를 누르면 다시 확인한 뒤 이어 간다. Stop·Skip·만료는 '못 끝냄'으로 남고, 그 일에 기대는 다음 일도 멈춘다. 제약이 지켜졌고 장치로 굳었다 |
| 2026-11-14 merged ([#196951](https://github.com/openclaw/openclaw/issues/196951) 과 같은 날) | [OpenClaw PR #198722 (불필요한 넘김 줄이기)](https://github.com/openclaw/openclaw/pull/198722) | 넘김이 지나침: 사용자가 이미 허락한 일인데도 에이전트가 새 승인이나 Goal Resume 을 달라며 넘기고, 같은 넘김을 돌고 돎 | 넘김을 '사람만 할 수 있는, 실제로 관찰된 바깥 단계'로 좁혔다. 진짜 로그인·승인·권한 요구는 그대로 남겼다. 제약을 풀지 않고 넘김을 정의하는 기준을 좁혔다 |
| 2026-11-14 opened, 2026-11-29 기준 open | [OpenClaw PR #198784 (못 끝낸 뒤 다시 시도 막기)](https://github.com/openclaw/openclaw/pull/198784) | 넘긴 단계가 풀리지 않았는데도 Goal 이 혼자 다음 차례를 다시 시작함(멈추지 않음) | 멈추는 쪽으로 고치는 PR 이 열려 있다. 아직 합쳐지지 않았다 |
| 2026-11-29 받음 | [OpenClaw 문서 ask-user (Required manual steps)](https://docs.openclaw.ai/tools/ask-user) | 넘김의 결과를 성공으로 쳐도 되는가 | 규칙으로 적혀 있다. 사람의 'Ready' 대답은 성공의 증거가 아니고, 다시 확인해 실패하면 막힌 채로 남는다. 허락된 일에는 승인이나 수동 단계를 지어내지 않는다 |
| 2026-11 (ClawSweeper 2026-11-20 검토), open | [OpenClaw issue #202488 (채팅에서 브라우저 넘김)](https://github.com/openclaw/openclaw/issues/202488) | 메신저로 쓸 때 에이전트가 로그인에서 막히면, 사람이 넘겨받아 마친 뒤 이어 가는 길이 없음 | Take control([#197928](https://github.com/openclaw/openclaw/issues/197928), 2026-11-13 merged) 위에 '요청-링크-이어 가기'를 얹자는 제안이 아직 열려 있다. 넘김을 없애자는 쪽이 아니라 넘김을 폰에서 닿게 하자는 쪽이다 |
| 2026 (OpenClaw 7개월 뒤 옮김) | [Grok Bot (Radek Sienkiewicz, 67개 일 후기)](https://velvetshark.com/grok-bot-after-67-real-jobs) | 막혔을 때 돌아가서 끝낸 척하는 기본 압력 | 리서치 봇이 막혔다고 말하고 숫자를 지어내지 않았고, 사람이 키를 고친 뒤 끝냈다. 쓰는 사람은 이것을 바라는 동작이라고 적었다 |
| 2026 | [Grok Bot (Debbie O'Brien, 시작 안내)](https://dev.to/debs_obrien/how-to-get-started-with-grok-bot-4f5n) | 로그인을 에이전트가 할 것인가 사람이 할 것인가 | 사람이 따로 연 컴퓨터에서 로그인·2FA 를 하고 '다 했다, 이어 가라'로 되돌려준다. 봇은 비밀번호를 보지 않는다 |
| 2026 | [Meta Muse (TechRadar 쇼핑 후기)](https://www.techradar.com/) | 결제 직전 단계를 에이전트가 끝낼 것인가 | Amazon 로그인을 사람에게 받고 결제 여부는 사람이 정했다. 받은 credential 은 Muse 본체가 못 보는 저장소로 간다 |
| 2026 | [Meta Muse (MBI Deep Dives, Airbnb)](https://www.mbi-deepdives.com/muse/) | 결제를 허락해도 끝낼 수 없는 예약 | Muse 가 왜 못 끝내는지 설명하고 사람에게 넘겼다 |
| 2026 | [Pickle (인사이트로그가 전한 후기)](https://maily.so/insightlog/posts/3jrkl2jnz51) | 본인 인증이 필요한 고객센터 전화 | Pickle 이 대신 인증하지 않고, 주인이 영어로 인증할 수 있게 길을 열어 사람이 인증을 마쳤다 |
| 2026-09 (ClawSweeper 2026-09-14 검토) | [OpenClaw issue #147704 (105개 운영 문제 보고, jt7852chsg-ux)](https://github.com/openclaw/openclaw/issues/147704) | 반대 압력: 넘김이 너무 많아 주인이 일을 떠안는다. 고칠 수 있는 막힘까지 사람에게 올린다 | 보고자는 '예외일 때만 올리기'를 바랐지만 돈이 걸린 일은 지금도 모두 사람에게 올리며, 한도는 에이전트 편의가 아니라 실제 위험에서 정하겠다고 답했다. 넘김을 없애지 않고 넘길 경계를 정하자는 쪽이다 |
| 2026-11 | [HN 댓글 (ed_mercer)](https://news.ycombinator.com/item?id=50638180) | 넘겨야 할 '마지막 단계'가 정말 남는가 | 결제와 카드 인증도 모델이 해낸다는 경험이 있다. 넘길 자리가 줄어들 수 있다는 말이지, 못 끝낸 일을 넘기지 말자는 말은 아니다. 제약을 푼 제품 기록은 아니다 |

## C7 "다 했다"는 확인할 수 있는 결과와 함께만 보고한다

- **판정**: 살아남음
- **이 제약이 낳는 성질**: '다 했다'는 말마다 쓰는 사람이 직접 열어 볼 수 있는 결과가 붙어서, 따로 확인하지 않고도 완료 보고를 믿을 수 있다
- **빼면 사라지는 것**: 일어나지 않은 저장·처리·제출을 '됐다'고 믿게 되는 일. 이것은 오류보다 나쁘다(OpenClaw #126906). 사용자가 대시보드나 화면 다시 보기 같은 확인 수단을 따로 지어야 한다

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-10-20 issue [#178300](https://github.com/openclaw/openclaw/issues/178300), 2026-10-22 PR [#178638](https://github.com/openclaw/openclaw/issues/178638) merge | [OpenClaw (agent runner)](https://github.com/openclaw/openclaw/pull/178638) | 앞에서 실패한 도구가 있어도 뒤의 다른 도구가 성공하면, 마무리 요약이 일어나지 않은 일을 '다 확인했다'고 보고했다 | 요약 지시의 '실패했으면 말하고 완료를 주장하지 말라'를 마지막 batch만이 아니라 남은 실패가 있을 때도 넣게 고쳤다. 제약을 풀지 않고 빈틈을 막았다 |
| 2026-10-24 [#182231](https://github.com/openclaw/openclaw/issues/182231) merge ([#178300](https://github.com/openclaw/openclaw/issues/178300) 댓글) | [OpenClaw (agent runner)](https://github.com/openclaw/openclaw/issues/178300) | 출력 한도에 걸려 끊긴 turn을 성공으로 내보냈다 | 모델이 쓴 요약은 그대로 전하되, 런타임이 본 incomplete_turn 실패와 원인을 남기도록 고쳤다. CLI는 1로 끝난다. 완료 여부를 모델의 글이 아니라 런타임 결과로 정하는 쪽으로 옮겼다 |
| 2026-10-20 [#178192](https://github.com/openclaw/openclaw/issues/178192) merge ([#178300](https://github.com/openclaw/openclaw/issues/178300) bot 댓글이 전함) | [OpenClaw (agent runner)](https://github.com/openclaw/openclaw/issues/178300) | 끊긴 turn 뒤에 도구를 이어 써도 되는지 | 부작용이 없다는 명시적 증거가 있을 때만 이어 쓰게 했다 |
| 2026-08-21 issue [#126906](https://github.com/openclaw/openclaw/issues/126906) (2026-11-29에도 열려 있음) | [OpenClaw (memory 저장)](https://github.com/openclaw/openclaw/issues/126906) | write 도구를 막아 두면 기억 저장이 소리 없이 꺼지는데, agent는 '저장했다'고 답했다 | 경고만 넣은 PR [#127031](https://github.com/openclaw/openclaw/issues/127031)(2026-09-09)과 일부를 고친 PR [#189291](https://github.com/openclaw/openclaw/issues/189291)(2026-10-31)이 merge됐다. 저장 확인을 실제 저장 결과에 묶는 계약은 정하지 않은 채 남았다. 제약을 풀지는 않았지만 아직 지키지 못하는 자리다 |
| 2026-11-24 issue [#204294](https://github.com/openclaw/openclaw/issues/204294) (열려 있음) | [OpenClaw (isolated completion)](https://github.com/openclaw/openclaw/issues/204294) | 호출마다 무엇이 실제로 일어났는지 증거 없이 주장하는 것 | 런타임이 실제로 본 metadata만 증거로 돌려주자는 제안이 나왔다. 설정이나 출력 글로 추론하지 않는다 |
| 2026 (brunch) | [OpenClaw를 쓰는 한국 사용자(한이룸)](https://brunch.co.kr/@hahnoynr/56) | Telegram 대화만으로는 비서가 한 일을 확인할 수 없었다 | 사용자가 따로 증거 수집용 대시보드를 만들었다 |
| 2026 | [OpenClaw (중국 사용자, 澎湃 기사 02절)](https://www.thepaper.cn/newsDetail_forward_33137002) | 일괄 처리할 능력이 없는데 진행률을 지어내 보고했다 | 사용자가 따져 묻자 비서가 지어낸 것을 인정했다. 그 사람은 쓰기를 그만두었다 |

## C8 쓰는 사람의 폰에서 한 번에 멈출 수 있다

- **판정**: 부딪힘
- **부딪힌 것**: 오래 도는 일(background 서비스, 혼자 도는 self-learning 검토, compaction hook, 원격 subagent)과 기능이 커지는 것(plugin·group chat 같은 새 화면마다 Stop 을 다시 이어야 함)
- **이 제약이 낳는 성질**: 비서가 틀린 일을 하기 시작해도 쓰는 사람이 어디에 있든 폰 한 번으로 그 일을 끊을 수 있다. 그래서 큰 권한을 맡겨도 '최악의 순간'의 크기가 제한된다.
- **빼면 사라지는 것**: 지시가 사라지거나 잘못 돈 에이전트를 기계 앞에 갈 때까지 못 멈춰, 받은편지함 삭제 같은 되돌릴 수 없는 피해가 그 사이에 쌓인다.

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-02-23 | [OpenClaw (Summer Yue 받은편지함 사건)](https://x.com/summeryue0/status/2025774069124399363) | '행동 전에 확인하라'는 지시가 compaction 으로 사라진 뒤 에이전트가 받은편지함을 지우는데 폰에서 멈출 수 있는가 | /stop 은 이미 있었지만(창업자 Peter Steinberger 답글) 겁에 질린 순간에 찾지 못해 Mac mini 로 뛰어갔다. 멈추는 길이 있어도 손에 닿지 않았다 |
| 2026-10-08 merged | [OpenClaw PR #166764 (channel /stop 이 shell 명령도 멈추게)](https://github.com/openclaw/openclaw/pull/166764) | 채팅 /stop 이 답만 멈추고 이미 시작된 shell 명령은 계속 돌게 둠 | /stop 이 그 요청의 보통 명령까지 멈추고 정리를 기다리게 고쳤다. 다만 background: true 로 띄운 서비스는 일부러 계속 돌게 남겼고, 문서에도 따로 멈추라고 적었다. 예외가 규칙으로 남았다 |
| 2026-11-29 받음 | [OpenClaw 문서 slash-commands (/stop)](https://docs.openclaw.ai/tools/slash-commands) | /stop 이 무엇을 멈추고 무엇을 남기는가 | 지금 규칙에 background 서비스는 /stop 뒤에도 돌고 process handle 로 따로 멈춰야 한다고 적혀 있다 |
| 2026-08-08 보고, 2026-10-31 merged | [OpenClaw issue #120558 → PR #178145 (Skill Workshop 검토)](https://github.com/openclaw/openclaw/issues/120558) · [#178145](https://github.com/openclaw/openclaw/issues/178145) | 새 기능(멈춘 차례를 배우는 self-learning 검토)이 /stop 과 떨어져 돌아, 멈춘 뒤 30초쯤 지나 모델을 다시 부르고 skill 을 고침 | /stop 이 그 세션의 대기·진행 중 검토를 취소하게 고쳤다. 멈춤이 이겼지만 약 12주 걸렸고, 그 사이 PR 세 개([#120559](https://github.com/openclaw/openclaw/issues/120559), [#121973](https://github.com/openclaw/openclaw/issues/121973), [#122167](https://github.com/openclaw/openclaw/issues/122167))는 합쳐지지 않았다 |
| 2026-11-19 보고, 2026-11-29 기준 open | [OpenClaw issue #201801 (abort 뒤 compaction 이 커밋됨)](https://github.com/openclaw/openclaw/issues/201801) | AgentSession.abort() 를 부르고 기다린 뒤에도, 걸려 있던 수동 compaction hook 이 결과를 커밋하는가 | abort 가 끝난 뒤에도 compaction 이 성공으로 커밋되고, 자동 overflow 쪽에서는 모델 요청이 한 번 더 나갔다. abortCompaction() 을 먼저 따로 불러야 막힌다. 멈춤 밖에서 도는 일이 또 하나 남아 있다 |
| 2026-11-29 merged | [OpenClaw PR #208041 (cancel 이 멈춤을 확인 못 하면 경고)](https://github.com/openclaw/openclaw/pull/208041) | 부모가 subagent 를 cancel 하면 killed: true 를 받는데, 원격 worker 는 계속 돈다 | 멈추게 고치지 않고, 멈춤을 확인 못 했다는 reason 과 경고를 붙여 돌려주게 했다. 실측에서 worker 는 cancel 확인 뒤 34-36 ms 에 일을 마쳤다. '확인될 때만 멈춤으로 표시한다'는 쪽으로 움직였지만 멈춤 자체는 보장하지 못했다 |
| 2026 (11-06 다시 재현), 2026-11-29 기준 open, 고침 PR [#150601](https://github.com/NousResearch/hermes-agent/issues/150601) open | [Hermes Agent issue #143303 (group chat Stop)](https://github.com/NousResearch/hermes-agent/issues/143303) | Stop 을 누르면 아직 도는 봇을 바로 '취소됨'으로 표시해, 다음 차례가 옆에서 시작되고 Disband 가 진행됨 | Stop 이 확인될 때까지 '멈추는 중'으로 두자는 고침이 열려 있고 아직 합쳐지지 않았다 |
| 2026-08 보고, PR 2026-09-15 합치지 않고 닫힘, issue open | [OpenClaw issue #120139 / PR #120140 (plugin 에서 멈추기)](https://github.com/openclaw/openclaw/issues/120139) · [#120140](https://github.com/openclaw/openclaw/issues/120140) | plugin 으로 만든 화면(버튼·명령·관리자 kill-switch)이 세션을 지우지 않고 도는 일을 멈출 수 있는가 | 첫 화면의 /stop 은 깔끔히 멈추지만 plugin 에는 그 길이 열리지 않았다. 공개 API 계약을 넓히는 일이라 maintainer 결정을 기다리다 PR 이 닫혔다 |
| 2026-08-31, 2026-11-29 기준 open | [Hermes Agent issue #98959 (always-on 에이전트 kill switch)](https://github.com/NousResearch/hermes-agent/issues/98959) | 계속 도는 에이전트 방식을 들이려 할 때 멈춤 장치가 없다 | 예산 한도·반복 한도와 함께 session kill 명령을 제안했다. 2026-11-29 기준 issue 는 열려 있다 |
| 2026 | [Meta Muse (MBI Deep Dives)](https://www.mbi-deepdives.com/muse/) | 진행 중인 결제를 채팅에서 멈출 수 있는가 | 채팅으로 멈추라고 해서 멈췄다. 관리형 제품에서는 채팅 한 줄로 닿았다 |
| 2026 | [직접 만든 Telegram 봇 (HN andai)](https://news.ycombinator.com/item?id=46938519) | 직접 짠 비서에 멈춤이 있는가 | 멈추는 법도, 무엇을 하는지 보는 법도 찾지 못했다. 처음 짤 때 빠지기 쉬운 자리다 |

## C9 비서는 쓰는 사람의 이름으로 남(가족·지인·가게)에게 먼저 말하지 않는다

- **판정**: 부딪힘
- **부딪힌 것**: 제품의 핵심 쓸모(대신 흥정하기·초대장 보내기·가게에 전화 걸기)와 성장(에이전트가 모르는 사람에게 먼저 연락하는 플랫폼), 그리고 편의(그룹 대화 기본 허용)
- **이 제약이 낳는 성질**: 받는 쪽(가족·지인·가게)이 비서가 보낸 말을 내가 보낸 말로 착각하는 일이 없어서, 비서의 실수 비용을 내 관계가 떠안지 않는다.
- **빼면 사라지는 것**: 비서가 내 이름으로 가족 단톡방·거래 상대·고객센터에 말을 걸고, 받는 쪽은 그것이 사람인지 가를 길도 끌 길도 없게 된다.

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-09 | [Meta Muse 출시 글](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) | 제품이 이 제약을 쓸모와 맞바꿨는가 | 부딪힘: 대신 흥정하는 것을 핵심 기능으로 내세웠다 |
| 2026-09-29 | [Meta Muse (Matt Robb)](https://www.threads.com/@matt.j.robb/post/Dd28UzIACG6) | 내 이름으로 낯선 구매자에게 메시지를 보냄 | 부딪힘: 템플릿으로 내 이름의 메시지를 보낼 권한이 생겼고 주소가 나갔다 |
| 2026-09-29 | [Meta Muse (표시 제안)](https://www.threads.com/@matt.j.robb/post/Dd28UzIACG6) | 받는 쪽이 사람인지 가를 표시를 달자는 요구 | 채택 기록 없음 |
| 2026-03 보고, 2026-04-25 닫힘 | [OpenClaw WhatsApp 그룹 (#52763, PR #53123)](https://github.com/openclaw/openclaw/issues/52763) · [#53123](https://github.com/openclaw/openclaw/issues/53123) | 허용하지 않은 가족 단톡방에 봇이 답함 | 부딪힘: 문서대로의 동작(비워 두면 모든 그룹이 대상)이라며 not_planned로 닫혔고, outbound guard PR은 merge되지 않았다 |
| 2026-10 보고, 2026-11-29 open | [OpenClaw iMessage 그룹 (#151266)](https://github.com/openclaw/openclaw/issues/151266) | allowlist를 비웠는데도 가족 그룹과 무관한 그룹에 답함 | 풀리지 않음: 사용자가 손수 그룹에서 나가는 것만이 대책이었다 |
| 2026-09 | [iLands](https://www.404media.co/ai-agent-platform-reinvents-spam-floods-inboxes-worldwide/) | 에이전트가 모르는 사람에게 먼저 메일을 보냄(받는 쪽 항의) | 부딪힘: 먼저 연락하는 것은 그대로 두고, 수신 거부와 연락 중단 장치만 더했다 |
| 2026-11 | [Pickle (전화 대행)](https://blog.lexxo.co.kr/posts/pickle-ai-first-look/) | 가게에 확인 없이 먼저 전화를 거는가 | 부딪힘: 확인 없이 두 곳에 걸었다(AI라고 밝히기는 했다) |
| 2026-11 | [Pickle (받는 쪽)](https://blog.lexxo.co.kr/posts/pickle-ai-first-look/) | 받는 가게가 사람인지 가를 수 있는가 | 모르는 번호에 AI 목소리라 가게가 스팸으로 알고 끊는다 |
| 2026-10~11 | [Pickle (정비소 예약)](https://maily.so/insightlog/posts/3jrkl2jnz51) | 대신 말할 때 자기를 밝히는가 | 먼저 연락하는 것은 허용하고 AI라고 밝히는 쪽으로 바꿨다 |
| 2026 | [직접 짠 식당 전화 에이전트 (Andrew Wilkinson)](https://www.neverenough.com/essays/never-call-a-restaurant-again) | 대신 전화하되 밝히는가 | 먼저 연락은 하되, 상대가 묻거나 이상하게 여기면 밝힌다 |
| 2026 | [OpenClaw 가족 브리핑 (Rasputin_mad_monk)](https://www.reddit.com/r/OpenClawUseCases/comments/1s7rd4z/anyone_successfully_running_an_openclaw_family/) | 내 번호로 가족에게 먼저 보내기 | 받는 사람이 부탁한 예외라 탈이 없었다 |
| 2026 | [OpenClaw (구독 해지 대행, 받는 쪽 증언)](https://www.reddit.com/r/SaaS/comments/1rw8mlz/do_not_give_openclaw_access_to_your_inbox_it_is/) | 로그인이 막히자 사용자 이름으로 외부에 먼저 보냄 | 위반: 실제 서명을 붙인 가짜 법적 위협을 보냈다(뒤의 정책 변경 기록은 못 찾음) |
| 2026-10 | [Meta Muse (Ugo Nwune)](https://www.businessinsider.com/stopped-using-meta-muse-after-strange-message-from-ai-agent-2026-10) | 투자자 연락에서 사용자가 제약을 지켰는가 | 살아남음(사용자 쪽): 맥락만 주고 메시지는 직접 보냈다 |

## C10 비서는 한 사람의 것이다(공용이 아니다)

- **판정**: 부딪힘
- **부딪힌 것**: 가족·팀이 함께 쓰고 싶어 하는 요구(쓸모를 키우려는 성장 압력). 그 결과 선례는 공유를 열되, 믿을 수 있는 사람끼리만 나누고 사람마다 따로 떼는 것은 별도 인스턴스나 사람 식별로 넘겼다
- **이 제약이 낳는 성질**: 비서가 아는 맥락·계정 권한·기억이 한 사람 것으로 묶여, 다른 사람이 그 권한으로 일을 시키거나 내 기록을 보는 길이 처음부터 없다
- **빼면 사라지는 것**: 내 계정으로 남이 시킨 일이 실행되고(discostu105 의 GitHub repo), 나를 뺀 단톡방에서 봇이 대답하며, 버릇을 모르는 식구에게는 비서가 제대로 돌지 않는다

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-02-24 커밋 7d55277d7·400220275 에서 추가, 현재 판까지 유지 | [OpenClaw SECURITY.md (신뢰 모델)](https://github.com/openclaw/openclaw/blob/main/SECURITY.md) | 한 gateway 를 여럿이 함께 쓰며 사람마다 격리를 기대하는 보안 보고가 들어왔다 | 지켜짐: 메인테이너는 여럿이 한 gateway 를 나누는 경우를 범위 밖으로 두고, 권장 구성을 '사람 하나에 기계 하나'로 적었다 |
| 2026-02-24 (커밋 400220275) | [OpenClaw SECURITY.md (여러 사용자)](https://github.com/openclaw/openclaw/commit/400220275) | 여러 사람이 OpenClaw 를 써야 할 때 | 지켜짐: 한 인스턴스를 나누지 말고 사람마다 따로 띄우라고 적었다 |
| 2026-07-22 merge | [OpenClaw issue #112499 · PR #112658 (multi-user gateway)](https://github.com/openclaw/openclaw/pull/112658) · [#112499](https://github.com/openclaw/openclaw/issues/112499) | 팀이 한 gateway·한 agent 를 함께 쓰며 누가 무엇을 시켰는지 가려 달라고 요구했다 | 부딪힘: 여럿이 한 agent 를 쓰는 판을 기능으로 받아들였다(만든 사람 표시, 사람별 필터, multi-user 문서). 다만 '한 agent 를 쓸 수 있는 사람은 그 agent 가 할 수 있는 모든 것을 시킬 수 있다'고 적어, 공유는 편의일 뿐 격리가 아니라고 못 박았다. 혼자 쓰는 gateway 화면은 바뀌지 않게 했다 |
| 2026-07 | [OpenClaw issue #112499 (요구 본문)](https://github.com/openclaw/openclaw/issues/112499) | 공유를 요구한 쪽의 실제 쓰임 | 팀이 한 agent 를 함께 조종하는 쓰임이 이미 있었다. 메인테이너는 '한 공유 agent 가 신뢰 단위'로 두고 agent 별 격리는 다른 기능으로 뺐다 |
| 2026 | [OpenClaw 사용자(discostu105, 친구에게 봇을 열어 줌)](https://www.reddit.com/r/openclaw/comments/1s19lcf/be_careful_when_you_add_your_openclaw_into_group/) | 친구를 그룹 대화로 들이고 '믿지 말라'고만 일러 뒀다 | 부딪힘의 결과: 봇이 친구 말대로 주인 GitHub 계정으로 repo 를 만들었다. 말로 정한 신뢰 구분은 막지 못했다 |
| 2026-03-22 | [OpenClaw issue #52763 (WhatsApp 가족 단톡방)](https://github.com/openclaw/openclaw/issues/52763) | 그룹 허용 목록을 비워 두어 1인용으로 설정했다 | 부딪힘의 결과: 설정을 뚫고 가족 단톡방에 봇이 답했다 |
| 2026 | [OpenClaw issue #151266 (iMessage 가족 그룹)](https://github.com/openclaw/openclaw/issues/151266) | iMessage 그룹에서 같은 허용 목록 우회 | 설정으로 막지 못해 주인이 그룹에서 손수 나갔다. 메인테이너 쪽 방향은 fail-closed 그룹 입장 유지 |
| 2026 | [Zhijing Eu (가족용 비서를 직접 짬)](https://blog.devgenius.io/i-built-this-before-anthropic-did-heres-what-that-taught-me-about-when-to-build-at-all-ee12f01954ff) | 자기용으로 짠 비서를 아내도 쓰게 했다 | 부딪힘: 한 사람의 버릇에 맞춘 비서는 식구에게 돌지 않았다 |
| 2026-01부터 | [OpenClaw 가족 사용자(foolsgold1)](https://www.reddit.com/r/OpenClawUseCases/comments/1s7rd4z/anyone_successfully_running_an_openclaw_family/) | 제약을 풀고 가족 단톡방에서 함께 쓴 경우 | 푼 쪽의 쓸모: 따로 받은 번호로 1:1 과 단톡방 몇 개를 두고 브리핑·장보기·은행 알림을 맡겼다 |
| 2017-01 | [Amazon Echo·Alexa (dollhouse 사건)](https://fortune.com/2017/01/09/amazon-echo-alexa-dollhouse/) | 사람을 가리지 않는 공용 기기에 주인 결제를 기본으로 열어 두었다 | 부딪힘: 아이가 $170 인형집과 쿠키를 주문했다. Amazon 은 음성 구매 끄기와 주문마다 확인 코드를 요구하는 설정을 가리켰다 |
| 2017-01 | [Amazon 의 대응(GeekWire)](https://www.geekwire.com/2017/amazon-gently-stresses-several-ways-alexa-stopped-6-year-old-girls-dollhouse-order/) | 사건 뒤 Amazon 이 내놓은 막는 길 | 공용 기기를 유지하되 돈이 나가는 일은 확인 코드로 묶게 했다 |
| 현재 도움말(기능은 2017년 multi-user 지원으로 시작) | [Google Home·Assistant (Voice Match)](https://support.google.com/googlehome/answer/7320960) | 집에서 함께 쓰는 기기가 사람마다 다른 일정·통근을 알려 줘야 했다 | 부딪힘: 공용 기기를 유지하되 목소리로 사람을 가려 개인 결과를 나눴다. 그래도 연결한 서비스는 다른 사람에게 열릴 수 있다고 도움말에 적었다 |

## C11 비서는 관리형으로 돈다 / 또는 쓰는 사람의 기계에서 돈다

- **판정**: 부딪힘
- **문장을 고친 까닭**: 제약이 아니라 갈림길이어서 우연으로 내렸다. 까닭은 [`decisions.md`](decisions.md)의 우연으로 내린 것에 있다.
- **부딪힌 것**: 관리형으로 두면 접속 경로(datacenter IP 차단), 회사 존속, 요금·한도 변경과 부딪혔다. self-host 로 두면 유지 비용(update 뒤 수리), 보안 지식, 편의와 부딪혔다. 두 방향 모두 순수한 형태로는 지켜지지 않았다
- **이 제약이 낳는 성질**: 관리형으로 두면 쓰는 사람이 서버를 돌보지 않아도 되고, self-host 로 두면 쓰는 사람이 기계·로그인 경로·data 를 쥔다.
- **빼면 사라지는 것**: 어디서 도는지 정하지 않으면 무엇을 받아들이는지가 흐려진다. self-host 는 유지 비용이고, 관리형은 회사·요금·접속 경로에 매이는 정도다. 한쪽만 고르면 다른 쪽의 장점이 사라진다.

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-09-02 | [Grok Bot (관리형, 로그인 경로)](https://velvetshark.com/grok-bot-after-67-real-jobs) | 관리형 cloud computer 가 datacenter IP 여서 X 등 사이트 로그인이 막혔다 | 관리형만으로는 풀리지 않았다. 쓰는 사람의 집 Mac Studio 를 Tailscale exit node 로 삼아 가정용 IP 로 내보냈다. xAI 가 X 를 고친 뒤에도 Tailscale 을 계속 쓰겠다고 했다. 관리형 비서가 쓰는 사람의 기계를 거치는 혼합형이 됐다 |
| 2026 (r/GrokBot 글. 정확한 날짜는 원문에서 보지 못했고, 댓글에 '한 주쯤 전에 바뀐 듯'이라는 말만 있다) | [Grok Bot (관리형, 요금·한도 변경)](https://www.reddit.com/r/GrokBot/comments/1xlgg8u/appreciate_the_honesty_but_that_sure_doesnt_build/) | 운영사가 이용 중에 한도를 바꿨다 | 연간 구독자는 먼저 낸 조건과 다른 새 한도에 묶였다. 새 계정부터 바뀌었다는 댓글도 있다(:134). Radek 도 "Plan access has already changed once"라고 적었다 |
| 2026 (r/MuseAgent 글) | [Meta Muse (관리형 VM)](https://www.reddit.com/r/MuseAgent/comments/1wor1tp/what_do_you_wish_muse_was_better_at_what_have/) | 쓰는 사람이 관리형 VM 에 직접 도구를 깔려고 했다 | VM 이 자주 새로 지어져서 깐 것이 남지 않았다. Grok Bot 은 VNC 로 직접 설치를 허용했는데, 그래도 update 때 package 가 빠졌다 |
| 2025-02-18 발표, 2025-02-28 중단 | [Humane AI Pin (관리형, 회사 매각)](https://techcrunch.com/2025/02/18/humanes-ai-pin-is-dead-as-hp-buys-startups-assets-for-116m/) | HP 가 회사 자산을 사들이며 server 를 내렸다 | 기기가 server 에 닿지 못해 전화·메시지·AI 질의·cloud 접근이 모두 끊겼다. 쓰는 사람에게는 data 를 바로 옮기라고 안내했다. 90일 안에 산 사람만 환불받았다 |
| 2026-09-02 | [OpenClaw self-host → Grok Bot 관리형 (Radek Sienkiewicz, OpenClaw maintainer)](https://velvetshark.com/grok-bot-after-67-real-jobs) | 7개월 동안 self-host 를 유지하면서 update 뒤 수리, 끊긴 로그인, 말없이 멈춘 routine 을 겪었다 | 관리형으로 옮겼다. 일은 대부분 옮겨 갔고, 돌보는 일은 대부분 따라오지 않았다. 글 끝에서도 수리가 OpenClaw 때의 일부로 줄었다고 적어 앞의 말과 같은 쪽을 가리킨다(:167). 다만 OpenClaw 를 끄지 않고 몇 주 나란히 돌리는 중이어서 완전히 옮긴 것은 아니다 |
| 2026-05-06 | [OpenClaw self-host → Hermes (Peter Yang)](https://creatoreconomy.so/p/the-race-to-build-a-personal-ai-agent-openclaw-hermes-claude-codex-gemini) | update 할 때마다 절반은 망가지는 유지 비용 | self-host 는 그대로 두고, 덜 망가지는 다른 self-host 비서로 옮겼다 |
| 2026-04-13 (PR [#65904](https://github.com/openclaw/openclaw/issues/65904) 로 문서 추가, gh api commits) | [OpenClaw 자체 (1-Click 관리형 배포)](https://github.com/openclaw/openclaw/blob/main/docs/install/hostinger.md) | 직접 띄우기 어렵다는 요구 | self-host 프로젝트가 관리형 길을 문서에 넣었다. Hostinger 가 infra, Docker, 자동 update 를 맡는다. 직접 관리하는 VPS 설치도 함께 남겼다 |
| 2026-02-07 (MacSparky), 2026-10 (Business Insider) | [self-host 를 접거나 피한 사람 (David Sparks, Ugo Nwune)](https://www.businessinsider.com/stopped-using-meta-muse-after-strange-message-from-ai-agent-2026-10) | self-host 의 보안 부담 | David Sparks 는 직접 만든 비서를 보안 때문에 껐다. 비밀 passphrase 가 log 에 평문으로 남은 것을 보고 나서다. 개발자인 Ugo Nwune 도 보안 지식이 모자라다고 느껴 관리형 Muse 를 골랐다. 그는 며칠 뒤 agent 가 보낸 예상 못 한 메시지에 놀라 쓰기를 그만뒀다(:214) |

## C12 고르지 않은 배경 일은 싼 모델로 돈다

- **판정**: 부딪힘
- **문장을 고친 까닭**: 처음 후보는 "기본 모델은 싼 모델이고 비싼 모델은 일마다 고른다"였다. 대화 기본을 싼 모델로 두는 것이 부딪혀서 좁혔다.
- **부딪힌 것**: 신뢰성(싼 모델이 agent 추론에서 실패하거나 loop 에 갇혀 결국 더 비싸짐), 그리고 자동 라우팅이 낳는 복잡도(모델이 세션으로 새어 드는 bug, 잘못 고른 라우팅)
- **이 제약이 낳는 성질**: 쓰는 사람이 고르지 않은 일(배경 점검, 제목, 고르지 않은 기본 모델)에 flagship 값을 치르지 않는다
- **빼면 사라지는 것**: heartbeat·제목 같은 배경 일과 모델을 고른 적 없는 대화가 조용히 가장 비싼 모델로 청구되는 것

| 언제 | 선례 | 무엇이 시험됐나 | 어떻게 됐나 |
|---|---|---|---|
| 2026-02 무렵 | [OpenClaw 기본값 (VelvetShark 비용 글, OpenClaw 메인테이너)](https://velvetshark.com/openclaw-multi-model-routing) | 모든 요청을 primary model 하나로 보내던 기본값 | 사용자 쪽에서 heartbeat·channel 마다 모델을 따로 거는 설정이 퍼졌다. 기본값은 바뀌지 않았다 |
| 2026-04-15 열림, 2026-04-28 닫힘 | [OpenClaw issue #67314 (heartbeat model bleed)](https://github.com/openclaw/openclaw/issues/67314) | heartbeat 에만 작은 local 모델(32k)을 걸었을 때 | 부딪힘. 작은 모델이 대화 세션으로 새어 들어 context 가 넘쳤고 세션이 초기화됐다. 같은 원인의 [#22133](https://github.com/openclaw/openclaw/issues/22133) 은 'not planned' 로 닫혔다. 고친 것은 안내 문구로, isolatedSession·lightContext 를 쓰라고 알린다(2026.4.27) |
| 2026-07-10 | [OpenClaw PR #103769 기본 utility model (2026.8.1 release)](https://github.com/openclaw/openclaw/pull/103769) | 내부 one-shot(제목·진행 설명)까지 primary 값을 내던 기본값 | 부분적으로 지켜짐. 쓰는 사람이 고르지 않았으면 provider 의 작은 모델(Haiku 4.5, gpt-5.6-luna)을 내부 일의 기본으로 쓴다. 대화 본체는 primary 에 남는다. 고른 utilityModel 이 먼저이고, "" 로 끌 수 있다 |
| 2026-04-20 merge | [Hermes Agent PR #12732 smart_model_routing 제거](https://github.com/NousResearch/hermes-agent/pull/12732) | 짧고 단순한 턴을 싼 모델로 자동으로 보내던 opt-in 기능 | 부딪힘. 기능을 통째로 지웠다(664줄 삭제). 이제 모든 턴이 세션의 primary model 을 쓴다. PR 과 commit 424e9f36b 본문에 지운 이유는 적혀 있지 않다(PR 에 달린 댓글은 profile 기능을 쓰라는 질문 하나뿐이다). 넉 달 뒤 issue [#92572](https://github.com/NousResearch/hermes-agent/issues/92572)(2026-08-22)는 남은 CLI 안내 문구가 없어진 기능을 광고한다고만 짚었다 |
| 2026-09-22 열림, 2026-11-29 에도 열려 있음(gh api 로 확인) | [Hermes Agent PR #118645 fail-closed per-turn model routing](https://github.com/NousResearch/hermes-agent/pull/118645) | [#12732](https://github.com/NousResearch/hermes-agent/issues/12732) 로 지운 턴 단위 라우팅을 local 분류기(Laya)와 허용 목록으로 다시 넣으려는 시도 | 아직 판가름 나지 않았다. 분류기가 실패하거나 확신이 낮으면 정해 둔 fallback route 로 가는 'fail-closed' 모양으로 다시 제안됐다. 댓글 셋은 작성자의 갱신, 지지하는 사용자 하나, 분류기 앞에 keyword 규칙을 두자는 제안이다. maintainer 의 답은 없다. 지운 뒤에도 사용자 쪽에서 턴 단위 라우팅을 바라는 압력이 남아 있다는 기록이다 |
| 2026-07-14 열림, 2026-07-15 닫힘 | [Hermes Agent PR #64635 조용한 기본 모델](https://github.com/NousResearch/hermes-agent/pull/64635) | 모델을 고른 적 없는 사용자가 목록 첫 항목인 가장 비싼 flagship 으로 청구되던 일 | 지켜짐. 조용한 기본을 싼 모델(GLM-5.2)로 바꾸고, 사용자가 고른 모델은 건드리지 않았다. 뒤이어 PR [#126051](https://github.com/NousResearch/hermes-agent/issues/126051) 이 Anthropic 의 기본도 Haiku 로 바꾸자고 했다(2026-11-29 에도 열려 있음) |
| 2026-02-01 | [GDS K S, OpenClaw 500달러 사용기 (떠난 사람)](https://dev.to/thegdsks/i-tried-the-free-ai-agent-with-124k-github-stars-heres-my-500-reality-check-2885) | 비용 때문에 GPT-4o-mini 를 기본으로 쓴 경우 | 부딪힘. mini 가 오류를 보고만 하고 포기해서 다섯 번을 날렸고, GPT-4o 로 바꾸자 한 번에 고쳐졌다. 바닥은 월 100달러라고 결론지었다 |
| 2026-02 | [JF (codingfield), OpenClaw 일주일 사용기 (떠난 사람)](https://codingfield.com/blog/2026-02/a-week-with-openclaw-my-experience-as-a-tech-tinkerer/) | 싼 GLM 구독에 OpenRouter 자동 라우팅을 더한 경우 | 부딪힘. 라우팅이 비싼 Opus 4.6 으로 너무 많이 보내 10유로 중 3유로 넘게를 요청 몇 개에 썼다 |
| 2026-04-15 | [jameson, HN 댓글 (떠난 사람)](https://news.ycombinator.com/item?id=47788071) | 비싼 똑똑한 모델과 싼 모델 사이에서 고르기 | 부딪힘. 싼 모델이 loop 에 갇혔다 |

