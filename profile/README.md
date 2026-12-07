# sec-lib-kr

웹 해킹·침투 테스트 학습에 쓰는 **공개 레포와 사이트 목록**. 모든 레포는 원본의 포크(사본)이며 원작자의 라이선스를 따름.
최신 내용 확인과 기여는 **원본 레포**에서. 포크는 정기적으로 원본과 동기화.

[학습 사이트](#학습-사이트) · [실습 앱](#실습-앱) · [참고서](#참고서) · [도구](#도구) · [AI 보안 스킬](#ai-보안-스킬) · [Active Directory · 퍼플팀](#active-directory--퍼플팀) · [학습·자격증](#학습자격증)

공부 순서는 [pentest-playbook의 학습 경로](https://github.com/mooooonmin/pentest-playbook#학습-경로) 참고.

## 학습 사이트

포크할 수 없는 사이트는 링크로 정리. 풀이 공개 전 각 사이트의 규칙 확인 필요.

| 분야 | 사이트 | 내용 |
| --- | --- | --- |
| 기초 | [OverTheWire](https://overthewire.org/wargames/) | SSH로 접속하는 워게임. Bandit(Linux 기초), Leviathan(기본 명령 활용) |
| 기초 | [pwn.college](https://pwn.college/) | 애리조나 주립대의 무료 실습 플랫폼, Linux 기초부터 제공. 풀이 게시 자제 요청 |
| 종합 | [Dreamhack](https://dreamhack.io) | 한국어 강의와 워게임 |
| 종합 | [CyLab Security Academy](https://picoctf.org/) | 카네기멜런대의 무료 학습 플랫폼(이전 이름 picoCTF) |
| 종합 | [TryHackMe](https://tryhackme.com) | 브라우저에서 하는 실습형 학습 |
| 종합 | [Hack The Box](https://www.hackthebox.com) | 실습 머신과 챌린지 |
| 웹 | [Natas](https://overthewire.org/wargames/natas/) | OverTheWire의 서버 쪽 웹 보안 기초 워게임 |
| 웹 | [Web Security Academy](https://portswigger.net/web-security) | PortSwigger의 무료 웹 보안 강의와 실습 |
| 웹 | [Hacker101 CTF](https://ctf.hacker101.com) | HackerOne의 무료 CTF |
| 시스템 | [Exploit Education](https://exploit.education/) | 가상머신 실습. Nebula(Linux 권한 상승), Phoenix(메모리 손상 기초), Fusion(최신 보호 기법) |
| 암호 | [CryptoHack](https://cryptohack.org) | 문제를 풀며 배우는 무료 암호학 학습 |
| 클라우드 | [flAWS](http://flaws.cloud), [flAWS 2](http://flaws2.cloud) | AWS 설정 실수를 다루는 실습 |
| 방어 | [CyberDefenders](https://cyberdefenders.org), [Blue Team Labs Online](https://blueteamlabs.online) | 블루팀 실습 |
| 참고 | [MITRE ATT&CK](https://attack.mitre.org), [OWASP Top 10](https://owasp.org/Top10/) | 공격 기법 분류, 주요 웹 취약점 목록 |

## 실습 앱

내 PC에서만 실행. 외부에 공개된 서버에는 띄우지 않음.

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [juice-shop](https://github.com/sec-lib-kr/juice-shop) | [juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) | OWASP 대표 웹 취약점 실습 앱, 점수판 제공 |
| [DVWA](https://github.com/sec-lib-kr/DVWA) | [digininja/DVWA](https://github.com/digininja/DVWA) | 고전 웹 취약점을 난이도별로 연습 |
| [crAPI](https://github.com/sec-lib-kr/crAPI) | [OWASP/crAPI](https://github.com/OWASP/crAPI) | API 보안 실습 |
| [WebGoat](https://github.com/sec-lib-kr/WebGoat) | [WebGoat/WebGoat](https://github.com/WebGoat/WebGoat) | 설명을 읽으며 푸는 OWASP 강의형 웹 실습 |
| [dvws-node](https://github.com/sec-lib-kr/dvws-node) | [snoopysecurity/dvws-node](https://github.com/snoopysecurity/dvws-node) | REST·GraphQL·SOAP·XML-RPC 취약점 실습 |
| [vulhub](https://github.com/sec-lib-kr/vulhub) | [vulhub/vulhub](https://github.com/vulhub/vulhub) | Docker로 띄우는 알려진 취약점 실습 환경 모음 |

## 참고서

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [hacktricks](https://github.com/sec-lib-kr/hacktricks) | [HackTricks-wiki/hacktricks](https://github.com/HackTricks-wiki/hacktricks) | 침투 테스트 기법 백과사전 |
| [PayloadsAllTheThings](https://github.com/sec-lib-kr/PayloadsAllTheThings) | [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | 취약점 유형별 페이로드·우회 기법 |
| [wstg](https://github.com/sec-lib-kr/wstg) | [OWASP/wstg](https://github.com/OWASP/wstg) | OWASP 웹 보안 테스트 가이드 |
| [CheatSheetSeries](https://github.com/sec-lib-kr/CheatSheetSeries) | [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | 취약점별 방어 방법 |
| [GTFOBins.github.io](https://github.com/sec-lib-kr/GTFOBins.github.io) | [GTFOBins/GTFOBins.github.io](https://github.com/GTFOBins/GTFOBins.github.io) | Linux 기본 프로그램 악용·권한 상승 |
| [LOLBAS](https://github.com/sec-lib-kr/LOLBAS) | [LOLBAS-Project/LOLBAS](https://github.com/LOLBAS-Project/LOLBAS) | Windows 기본 프로그램 악용 |
| [The-Hacker-Recipes](https://github.com/sec-lib-kr/The-Hacker-Recipes) | [The-Hacker-Recipes/The-Hacker-Recipes](https://github.com/The-Hacker-Recipes/The-Hacker-Recipes) | Active Directory 등 침투 기법 안내서 |
| [InternalAllTheThings](https://github.com/sec-lib-kr/InternalAllTheThings) | [swisskyrepo/InternalAllTheThings](https://github.com/swisskyrepo/InternalAllTheThings) | Active Directory·내부망 침투 치트시트 ([사이트](https://swisskyrepo.github.io/InternalAllTheThings/)). 원본에 라이선스 표기 없음 |
| [ASVS](https://github.com/sec-lib-kr/ASVS) | [OWASP/ASVS](https://github.com/OWASP/ASVS) | OWASP 애플리케이션 보안 검증 기준. 웹 앱이 갖춰야 할 보안 요구사항 목록 |
| [mastg](https://github.com/sec-lib-kr/mastg) | [OWASP/mastg](https://github.com/OWASP/mastg) | OWASP 모바일 앱(Android·iOS) 보안 테스트 가이드 |
| [masvs](https://github.com/sec-lib-kr/masvs) | [OWASP/masvs](https://github.com/OWASP/masvs) | OWASP 모바일 앱 보안 검증 기준. mastg가 점검하는 요구사항 목록 |
| [www-project-top-10-for-large-language-model-applications](https://github.com/sec-lib-kr/www-project-top-10-for-large-language-model-applications) | [OWASP/www-project-top-10-for-large-language-model-applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) | OWASP LLM 애플리케이션 10대 보안 위험(프롬프트 인젝션 등) |
| [the-book-of-secret-knowledge](https://github.com/sec-lib-kr/the-book-of-secret-knowledge) | [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | 보안·네트워크·시스템 관리 도구와 치트시트 모음. 원본은 2024년 11월 이후 업데이트 없음 |

## 도구

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [SecLists](https://github.com/sec-lib-kr/SecLists) | [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) | 디렉터리·계정·비밀번호 사전 파일 |
| [PEASS-ng](https://github.com/sec-lib-kr/PEASS-ng) | [peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) | linPEAS·winPEAS 권한 상승 점검 |
| [pentagi](https://github.com/sec-lib-kr/pentagi) | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | 격리된 Docker 환경에서 도구를 실행하는 AI 에이전트 자율 침투 테스트 시스템 |
| [artex-ko](https://github.com/sec-lib-kr/artex-ko) | [jiwoochris/artex-global](https://github.com/jiwoochris/artex-global) | LLM 멀티 에이전트 자율 침투 테스트 시스템 ARTEX의 다국어판(한국어 지원) |
| [artex-ko-plus](https://github.com/sec-lib-kr/artex-ko-plus) | [bdg9412/artex-ko-plus](https://github.com/bdg9412/artex-ko-plus) | ARTEX 한국어판 기반의 방어 검증·침해 조사·자율헌팅 도구(AegisLoop) |
| [ghidra](https://github.com/sec-lib-kr/ghidra) | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) | 미국 NSA가 만든 리버스 엔지니어링 프레임워크. 디스어셈블·디컴파일·스크립팅 |
| [codex-security](https://github.com/sec-lib-kr/codex-security) | [openai/codex-security](https://github.com/openai/codex-security) | OpenAI의 코드 취약점 탐지·검증·수정 CLI와 TypeScript SDK |
| [AutoRuns](https://github.com/sec-lib-kr/AutoRuns) | [p0w3rsh3ll/AutoRuns](https://github.com/p0w3rsh3ll/AutoRuns) | 침해사고 대응 때 Windows 자동 실행(지속성) 항목을 수집하는 PowerShell 모듈 |
| [aimap](https://github.com/sec-lib-kr/aimap) | [BishopFox/aimap](https://github.com/BishopFox/aimap) | 외부에 노출된 MCP 서버·Ollama·vLLM 등 AI 서비스를 찾아 점검하는 도구 |
| [garak](https://github.com/sec-lib-kr/garak) | [NVIDIA/garak](https://github.com/NVIDIA/garak) | NVIDIA의 LLM 취약점 스캐너. 프롬프트 인젝션·탈옥·데이터 유출 등을 자동 점검 |
| [Netryx-Astra-V2-Geolocation-Tool](https://github.com/sec-lib-kr/Netryx-Astra-V2-Geolocation-Tool) | [sparkyniner/Netryx-Astra-V2-Geolocation-Tool](https://github.com/sparkyniner/Netryx-Astra-V2-Geolocation-Tool) | 거리 사진으로 촬영 위치를 추정하는 이미지 지오로케이션 도구(OSINT) |
| [zmap](https://github.com/sec-lib-kr/zmap) | [zmap/zmap](https://github.com/zmap/zmap) | 인터넷 전체 규모를 빠르게 훑는 단일 패킷 네트워크 스캐너 |
| [zgrab2](https://github.com/sec-lib-kr/zgrab2) | [zmap/zgrab2](https://github.com/zmap/zgrab2) | ZMap으로 찾은 호스트의 배너·TLS 등 애플리케이션 계층 정보를 수집하는 스캐너 |
| [unleashed-firmware](https://github.com/sec-lib-kr/unleashed-firmware) | [DarkFlippers/unleashed-firmware](https://github.com/DarkFlippers/unleashed-firmware) | Flipper Zero용 비공식 펌웨어. Sub-GHz·RFID·NFC 등 무선·하드웨어 실습 |

## AI 보안 스킬

Claude Code 같은 코딩 에이전트에 설치해 쓰는 스킬과 MCP 서버. 허가받은 대상에만 사용.

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [security-audit-skill](https://github.com/sec-lib-kr/security-audit-skill) | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Cloudflare의 코드 보안 감사 스킬. 정찰부터 후보 검증·독립 재확인까지 6단계로 진행하고 결과를 기계가 읽을 수 있는 형식으로 남김 |
| [Claude-BugHunter](https://github.com/sec-lib-kr/Claude-BugHunter) | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 버그 바운티·외부 레드팀용 Claude Code 스킬 묶음. 24개 취약점 유형별 공개 보고서 패턴 수록 |
| [rea](https://github.com/sec-lib-kr/rea) | [morluto/rea](https://github.com/morluto/rea) | 앱 동작부터 네이티브 바이너리까지 에이전트로 리버스 엔지니어링하는 MCP 서버 |

## Active Directory · 퍼플팀

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [GOAD](https://github.com/sec-lib-kr/GOAD) | [Orange-Cyberdefense/GOAD](https://github.com/Orange-Cyberdefense/GOAD) | Active Directory 침투 실습 환경 |
| [atomic-red-team](https://github.com/sec-lib-kr/atomic-red-team) | [redcanaryco/atomic-red-team](https://github.com/redcanaryco/atomic-red-team) | MITRE ATT&CK 기법별 공격 테스트 |
| [sigma](https://github.com/sec-lib-kr/sigma) | [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | 공통 형식 탐지 규칙 |

## 학습·자격증

OSCP 같은 자격증 준비에 쓰는 개인 정리 자료. 2024년 11월 OSCP+ 개편 전 자료가 많으므로 시험 형식은 OffSec 공식 안내로 확인.

| 포크 | 원본 | 내용 |
| --- | --- | --- |
| [OSCP-Human-Guide](https://github.com/sec-lib-kr/OSCP-Human-Guide) | [six2dez/OSCP-Human-Guide](https://github.com/six2dez/OSCP-Human-Guide) | 합격자가 정리한 준비 과정과 시험 요령. 2022년 이후 갱신 없음 |
| [PWK-OSCP-Preparation-Roadmap](https://github.com/sec-lib-kr/PWK-OSCP-Preparation-Roadmap) | [security-prince/PWK-OSCP-Preparation-Roadmap](https://github.com/security-prince/PWK-OSCP-Preparation-Roadmap) | 주제별 준비 로드맵과 자료 링크 |
| [OSCP-Tricks](https://github.com/sec-lib-kr/OSCP-Tricks) | [rodolfomarianocy/OSCP-Tricks](https://github.com/rodolfomarianocy/OSCP-Tricks) | 강의·실습 문제·연습 머신을 모은 준비 가이드 |
| [Hack-the-Box-OSCP-Preparation](https://github.com/sec-lib-kr/Hack-the-Box-OSCP-Preparation) | [rkhal101/Hack-the-Box-OSCP-Preparation](https://github.com/rkhal101/Hack-the-Box-OSCP-Preparation) | OSCP와 비슷한 Hack The Box 머신 풀이 모음. 2020년 이후 갱신 없음 |
| [OSCP-Cheatsheet](https://github.com/sec-lib-kr/OSCP-Cheatsheet) | [saisathvik1/OSCP-Cheatsheet](https://github.com/saisathvik1/OSCP-Cheatsheet) | 정찰부터 권한 상승·AD까지 단계별 명령 치트시트 |
| [oscp_cheatsheet](https://github.com/sec-lib-kr/oscp_cheatsheet) | [CountablyInfinite/oscp_cheatsheet](https://github.com/CountablyInfinite/oscp_cheatsheet) | 합격 과정에서 쓴 명령·도구·기법 모음. 2021년 이후 갱신 없음 |
| [OSCP-Notes-Template](https://github.com/sec-lib-kr/OSCP-Notes-Template) | [Twigonometry/OSCP-Notes-Template](https://github.com/Twigonometry/OSCP-Notes-Template) | 복습 노트용 Obsidian 볼트 템플릿 |

---

모든 자료는 **허가된 실습 환경에서 학습 목적으로만** 사용.
