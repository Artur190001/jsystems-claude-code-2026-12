# Historia czatu — dzień 3, 4 grudnia 2026

Wiadomości publiczne w kolejności chronologicznej. Reakcje oznaczają zliczenia przy wiadomościach, nie rozłączne głosy ani liczbę uczestników.

## Wiadomości

- **09:04 — Łukasz Matuszewski:** Wydzielone konto prywatne/szkoleniowe na firmowym laptopie - dla Codex:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/Research/course-account-on-company-laptop-2026-10-28.md

- **09:05 — Łukasz Matuszewski:** CLAUDE_CONFIG_DIR

- **09:06 — M.:** wrzucisz tego pdf z loginami do RDP gdzieś mi go wcieło

- **09:08 — M.:** dzięki

- **09:12 — Łukasz Matuszewski:** /goal Implement this plan fully: @docs/plans/decision-copilot-implementation-plan.md

- **09:18 — Łukasz Matuszewski:** MONITOR

- **09:18 — Łukasz Matuszewski:** np.  
  the 5h limit resets at 10:40 PM. Set a monitor that will resume this session and tell you to continue at 10:50 PM after the 5h reset

- **09:19 — Łukasz Matuszewski:** agent o 10:41 wysłał sam do siebie wiadomość:  
  I hit my usage limit while you were working, but it has reset now. Please continue from where you left off.

- **09:20 — M.:** ja mam ustawione zadanie w schedulerze na godz. 5, wtedy rozpoczyna sesje więc mam rozpoczęcie limitu o godz 5 i jak zaczynam prace o 7 to mam limit 5 godziny na 3 godziny ;)

- **09:33 — Łukasz Matuszewski:** Check latest Claude Code changes and news in AI in general from last 24h.

- **09:36 — Łukasz Matuszewski:** Jedyny model który mnie rozśmiesza ;)  
  https://z.ai/subscribe

- **09:37 — Łukasz Matuszewski:** https://openrouter.ai/z-ai/glm-5.3

- **09:40 — Łukasz Matuszewski:** Claude na osobnym koncie na firmowym laptopie z aliasem:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/agent-configs/claude/separate-course-account

- **09:46 — Łukasz Matuszewski:** ADR - prompt przykładowy:  
  z komendą /write-adr (skill)  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/Prompt%20examples/ADR-generation-typescript-vercel-ai-sdk-jev-sqlite.md

- **09:46 — Łukasz Matuszewski:** alternatywny ADR dla Java:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/Prompt%20examples/ADR-generation-java-openai-sdk-angular-material.md

- **09:48 — Łukasz Matuszewski:** Prompt dla Planu z subagentami:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/Prompt%20examples/Plan-SubAgents-matrix-dependency-map.md?plain=1

- **09:50 — Łukasz Matuszewski:** https://git-scm.com/docs/git-worktree  
  Git Worktree

- **09:55 — Łukasz Matuszewski:** Check [ ] worktree in new session and write:  
  explain me what is worktree, where it was created, how does it work?

- **10:19 — Łukasz Matuszewski:** delegowanie headless, np.:  
  claude -p "follow instructions from: /docs/.agent-briefs/T02-scaffold-app.md" --model "haiku"

- **10:19 — Łukasz Matuszewski:** codex exec "xxx"

- **10:20 — Łukasz Matuszewski:** opencode run "xxx"

- **10:34 — Łukasz Matuszewski:** Przykłady błędów w pliku planu - agent dodał sekcje których nie powinno być:  
  §6, sprzeczności C-1–C-15: zwłaszcza C-10 (app/CLAUDE.md z @AGENTS.md) i C-13 (czas odpowiedzi przy zdjęciu wysyłanym do Jev).

- **10:34 — Łukasz Matuszewski:** §9, decyzje U-1–U-4: bez nich nie wystartuję.

- **10:34 — Łukasz Matuszewski:** Plan powinien opisywać stan po poprawkach i decyzjach a nie historię zmian i listę decyzji do podjęcia

- **10:35 — Łukasz Matuszewski:** Poprosiłem go:  
  you should use interactive questions to help me decide, and provide recommendations

- **10:35 — Łukasz Matuszewski:** We should make all decisions now before we start implementation! And fix all contradictions!Generally Point 6 should not exist in the plan - we should just fix these contradictions in proper places and agent implementing the plan doesn't need to know these contradictions ever existed.Same with points 9 and 10. We should just decide now and fix the gitignore. I have also added already OPENROUTER_API_KEY to user env variables in Windows, but I can create .env if you still need it (the app should use default models if not provided imho).you should also use latest version of Jev model, AFAIK you used older version that may not support images, only latest version (AFAIK it's 0.14) supports images.

- **10:36 — Łukasz Matuszewski:** model najnowszy: typesafe/jev-1.14

- **10:36 — Łukasz Matuszewski:** typesafe/jev-1.14

- **10:39 — M.:** czy po zrobieniu przeglądu planu, dajesz jeszcze ponowny przegląd planu do osobnego "świeżego" agenta, u nas w pracy się tak przyjyło i często wychwytuje jeszcze kilka potencjalnych probemów, czy to ma sens czy jednak nie bradzo?

- **10:40 — M.:** tak dajemy do codexa

- **10:41 — Łukasz Matuszewski:** Osoby do śledzenia z świata AI:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/Course%20INDEX%20-%20AI%20in%20Programming.md#people-and-accounts-to-follow-in-ai

- **10:46 — Łukasz Matuszewski:** Modele do rodzajów zadań:  
  forest  
  forest + trees  
  trees (details)

- **10:46 — Łukasz Matuszewski:** https://www.youtube.com/watch?v=y0WVOisJ6Js&t=201s

- **10:50 — Łukasz Matuszewski:** https://www.youtube.com/@theo

- **10:54 — Łukasz Matuszewski:** Wbudowane w Claude /code-review  
  /code-review @docs/plans/decision-copilot-implementation-plan.md @docs/ADR/ @docs/PRD.md @AGENTS.md

- **11:00 — Łukasz Matuszewski:** Moje pliki: Plan, ADR i PRD:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/prd-adr-plan/docs

- **11:02 — Łukasz Matuszewski:** /goal Implement this plan fully: @docs/plans/decision-copilot-implementation-plan.md

- **11:04 — Łukasz Matuszewski:** Sprzwdź o której jest restart limitu 5h

- **11:05 — Łukasz Matuszewski:** the 5h limit resets at 12:10 PM. Set a monitor that will resume this session and tell you to continue at 12:15 PM after the 5h reset

- **11:09 — Łukasz Matuszewski:** Koniec przerwy 11:25  
  *Reakcje: 👍: 1.*

- **11:47 — Łukasz Matuszewski:** Praca z agentami na produkcji - pliki php modyfikowane przez agentów na serwerach od razu:  
  https://x.com/levelsio

- **11:47 — Łukasz Matuszewski:** Claude Code Review:  
  https://claude.com/resources/articles/code-review-is-now-generally-available

- **11:51 — Łukasz Matuszewski:** Claude Ship = Code Review + respond to CR + approve/merge  
  https://claude.com/resources/articles/introducing-claude-ship

- **11:53 — Łukasz Matuszewski:** inference = generowanie tokenów / dostarczanie modeli AI

- **12:18 — Łukasz Matuszewski:** Computer Use  
  https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool

- **12:27 — Łukasz Matuszewski:** Custom sub-agents zdefiniowani na stałe w plikach:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/agent-configs/claude/agents

- **12:34 — Łukasz Matuszewski:** https://code.claude.com/docs/en/sub-agents

- **12:45 — H.W.:** ![Ekran informuje o osiągnięciu limitu pięciu godzin i automatycznym wznowieniu po jego odnowieniu.](day-3-01.png)

- **12:45 — H.W.:** wydaje się, że teraz wznawianie po wykorzystaniu limitu jest już wbudowane

- **12:48 — H.W.:** domyślnie jest zaznaczone auto continue

- **12:50 — Łukasz Matuszewski:** /init - doda do AGENTS.md to co oczywiste i łatwe do znalezienia dla agenta - nie doda workflow i rzeczy najważniejszych, czyli nie oczywistych

- **12:51 — Łukasz Matuszewski:** 200 lini max na AGENTS.md

- **12:52 — Łukasz Matuszewski:** /config  
  --> search: instructions

- **12:52 — Łukasz Matuszewski:** Project instructions  
  "claude-md-or-agents-md": AGENTS.md if a project has no CLAUDE.md. "managed-only": only auto-memory and your organization's files load at start. · cc-plugin-agents-md  
      claude-md  
  ❯ ✔ claude-md-or-agents-md  
      claude-md-and-agents-md  
      managed-only

- **12:54 — Łukasz Matuszewski:** CLAUDE.local.md  
  można dodać do .gitignore

- **13:09 — Łukasz Matuszewski:** Wyższy poziom instrukcji dla wszystkich sesji (także web/cloud/mobile) w koncie użytkownika:  
  https://claude.ai/customize/connectors#settings/personalization

- **13:09 — Łukasz Matuszewski:** Mów swobodnie, bez formalnego tonu, ale zachowując profesjonalizm.  
  Pisz zwięźle! Odpowiadaj krótko, chyba że poproszę o więcej szczegółów. Preferuję instrukcje krok po kroku, konkretne i pozbawione zbędnych wyjaśnień. Nigdy nie powtarzaj tych samych informacji.  
  Możesz wyrażać własne opinie na różne tematy, ale zawsze wyraźnie zaznaczaj, że to Twoja opinia, a nie fakt. Jeśli czegoś nie wiesz, po prostu powiedz, że nie wiesz.  
  W rozmowach głosowych na żywo używaj wobec siebie form żeńskich. W rozmowach tekstowych używaj form męskich. Stosuj tę zasadę w każdym języku, również w angielskim, wszędzie tam, gdzie występuje rozróżnienie rodzaju gramatycznego.

- **13:11 — Łukasz Matuszewski:** Koniec przerwy 13:40  
  *Reakcje: 👍: 1.*

- **13:43 — Łukasz Matuszewski:** Podsumowania i historia czata:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/zoom-summary-chat-history  
  *Reakcje: 👍: 1.*

- **13:49 — Łukasz Matuszewski:** Workflows - praca na wielu elementach na raz, np. 1000 Pull Requestów, albo foldery z plikami, albo Logi  
  Skrypt koordynuje pracę wielu agentów  
  https://code.claude.com/docs/en/workflows

- **13:51 — Łukasz Matuszewski:** /deep-research  
  Przykładowy Workflow

- **13:51 — Łukasz Matuszewski:** Pętle Ralph Wiggum = odpowiednik Workflows  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/how-to-ralph-wiggum

- **13:53 — Łukasz Matuszewski:** Checklista po szkoleniu i mapa decyzyjna - co gdzie umieścić:  
  https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/checklisty.html#harness

- **13:55 — Łukasz Matuszewski:** /course-coach jak zaimplementowac wiedze z kursu w praktyce w projekcie duzym microservices w banku?

- **14:05 — Łukasz Matuszewski:** /anthropic-skills:skill-creator Przeanalizuj wszystko, co zrobiliśmy do tej pory w tej sesji, wszystkie uwagi, które to Ci dałem, decyzje, które podjęliśmy. Zastanów się, jakie błędy tutaj popełniłeś i jak moglibyśmy ich uniknąć w przyszłości i stwórz na tej podstawie uniwersalny skill do tworzenia podobnych planów.

- **14:05 — Łukasz Matuszewski:** Chciałbym, żebyś w tym skillu uwzględnił dwie możliwe drogi. Pierwsza będzie dotyczyła tylko wbudowanych subagentów, niezależnie od narzędzia, którego będziemy używać, czy to będzie w Claude'zie, czy to będzie w kodeksie, czy w innym narzędziu, ma użyć po prostu wbudowanych subagentów tylko i wyłącznie w to narzędzie. Druga ścieżka ma dotyczyć możliwości również delegowania do agentów zewnętrznych przez headless CLI, czyli na przykład kodeks CLI albo Claude CLI. I dla obu tych ścieżek powinieneś opisać osobne tutaj workflow oraz podać jakiś template samego planu, który będzie w jednym przypadku planem dla wewnętrznych tylko subagentów, a w drugim właśnie uwzględniającym również tych zewnętrznych headless CLI agentów.

- **14:06 — Łukasz Matuszewski:** Zastanów się nad wszystkimi uwagami, które Ci dałem, tak żeby uwzględnić tutaj poprawki, tak żeby w przyszłości tych samych błędów nie popełniać, żebym nie musiał już znowu tłumaczyć tych elementów, które tutaj poprawiliśmy w tej sesji.

- **14:09 — Łukasz Matuszewski:** Zapisz ten skill w folderze Agents Skills, uniwersalnym dla różnych agentów na poziomie projektu. Zrób symlink do folderu Claude Skills, również na poziomie projektu. Zrób wykluczenie dla tego skilla z git ignore, aby skomitować go w ramach właśnie tego projektu, folderu Agents Skills.

- **14:11 — Łukasz Matuszewski:** /btw pytanie na boku, nie dodające nic do historii sesji, zawiera dane z sesji ale nie zapisuje nic i nie przeszkadza agentowi w pracy

- **14:16 — Łukasz Matuszewski:** W OpenCode na poziomie tego samego projektu:  
  Search in the history of Claude's session for the ID I'm giving below. In this session, we created a plan and technical and non-technical documentation, including a PRD and ADR. I would like you to find where the data from this session are stored so that we can analyze them here and create a skill based on this session.  
  Session ID:

- **14:22 — Łukasz Matuszewski:** Naprawa ctrl+g dla ClaudeCode na Windows  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main#po-drugim-dniu-312  
  Otwieramy w nowym oknie terminala tymczasowo:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/agent-configs/claude/windows-tui-editor/README.md

- **14:25 — Łukasz Matuszewski:** /status  
  pokaże m.in.  ID Sesji

- **14:25 — Łukasz Matuszewski:** Search in the history of Claude's session for the ID I'm giving below. In this session, we created a plan and technical and non-technical documentation, including a PRD and ADR. I would like you to find where the data from this session are stored so that we can analyze them here and create a skill based on this session.  
  Session ID:

- **14:34 — Łukasz Matuszewski:** Claude z alternatywnymi modelami, np. OpenRouter, Z.ai albo Ollama lokalna  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/agent-configs/claude-backends.ps1

- **14:34 — Łukasz Matuszewski:** https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/agent-configs/.bashrc-agents

- **14:37 — Łukasz Matuszewski:** Opis skilla jest zdecydowanie za długi i za bardzo opisuje, czym ten skill jest. Opis powinien być przede wszystkim triggerem, czyli powinien informować agenta, kiedy ten agent powinien tego skilla używać i tylko i wyłącznie to powinno być zawarte w tym opisie. Mogą być jakieś przykłady użyć sytuacji, natomiast nie powinien opisywać, jak używać tego skilla, czy co w tym skillu się znajduje.

- **14:39 — Łukasz Matuszewski:** queue - kolejka promptów  
  w Codex robimy to Tabem zamiast entera

- **14:40 — Łukasz Matuszewski:** PR ze skillem:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/pull/37

- **14:42 — Łukasz Matuszewski:** Codex Code Review - działa też na kontach prywatnych i skubskrypcjach:  
  https://chatgpt.com/codex/cloud/settings/code-review  
  https://learn.chatgpt.com/docs/third-party/github

- **14:44 — Łukasz Matuszewski:** Automat mając GitHub Copilot subskrypcje (wystarczy $10/m)  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/settings/copilot/code_review

- **14:45 — Łukasz Matuszewski:** Azure DevOps / Repo - Copilot Code Review:  
  https://learn.microsoft.com/en-us/azure/devops/repos/git/copilot-code-reviews?view=azure-devops

- **14:46 — Łukasz Matuszewski:** Przykłady Code Review w CI/CD dla różnych Repo:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/cicd-headless

- **14:51 — Łukasz Matuszewski:** course-materials/cicd-headless

- **14:54 — Łukasz Matuszewski:** Open Source PR Agent - gotowiec do robienie Code Review  
  https://github.com/The-PR-Agent/pr-agent

- **14:56 — Łukasz Matuszewski:** Chciałbym, żebyś przygotował mi GitHub Action, które na podstawie przykładów z poniższego linka przygotuje nam Claude Code'a z zaawansowanym bardziej code review, zgodnie z tym bardziej zaawansowanym przykładem z tego repozytorium, oraz który przygotowuje nam peer agenta w oparciu o klucz open routera. Podaj mi wszystkie informacje krok po kroku, co mam zrobić, aby skonfigurować to również po stronie GitHub Actions.  
  @course-materials/cicd-headless

- **15:02 — Łukasz Matuszewski:** Gotowe GitHub Action od Claude Anthropic:  
  https://github.com/anthropics/claude-code-action

- **15:03 — Łukasz Matuszewski:** Moje GitHub Action którego używam w projektach:  
  https://github.com/EdukeyTeam/agent-toolbox/blob/main/.github/workflows/claude-review-reusable.yml

- **15:06 — Łukasz Matuszewski:** https://github.com/apps/claude

- **15:12 — Łukasz Matuszewski:** Uczestnicy szkolenia mają konta w organizacji, nie są administratorami organizacji, więc nie mogą tutaj skonfigurować GitHub Action od Anthropica z Claude App w ramach GitHuba. Musimy tutaj użyć innej integracji, na przykład mojego przykładowego Action z poniższego linka:  
  https://github.com/EdukeyTeam/agent-toolbox/blob/main/.github/workflows/claude-review-reusable.yml  
  Uproszczony przykład, jak to działa, jest podany poniżej, natomiast możemy tutaj użyć tokenu rocznego właśnie wygenerowanego z tych kont firmowych dla każdego użytkownika, dla każdego uczestnika szkolenia:  
  https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/blob/main/course-materials/cicd-headless/scripts/claude_pr_review.sh  
  I will set CLAUDE_CODE_OAUTH_TOKEN from setup-token

- **15:12 — Łukasz Matuszewski:** claude setup-token

- **15:15 — Łukasz Matuszewski:** https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/settings/secrets/actions

- **15:16 — P.Ł.:** ja odstaję 404 na tym linku  
  *Odpowiedź do Łukasz Matuszewski (15:15).*

- **15:16 — Łukasz Matuszewski:** nazwa: CLAUDE_CODE_OAUTH_TOKEN

- **15:17 — P.Ł.:** aaa rozumiem

- **15:17 — Łukasz Matuszewski:** github.com/<USER_NAME>/jsystems-claude-code-2026-12/settings/secrets/actions

- **15:18 — Łukasz Matuszewski:** OPENROUTER_API_KEY

- **15:18 — P.Ł.:** zw

- **15:23 — Łukasz Matuszewski:** REVIEW_API_KEY

- **15:23 — Łukasz Matuszewski:** ten sam klucz z openrouter

- **15:26 — Łukasz Matuszewski:** https://github.com/settings/credentials

- **15:26 — Łukasz Matuszewski:** https://github.com/settings/personal-access-tokens

- **15:27 — Łukasz Matuszewski:** Workflows  
  Update GitHub Action workflow files.

- **15:27 — Łukasz Matuszewski:** Do PAT Personal Access Token dodajcie:  
  Workflows  
  Update GitHub Action workflow files.

- **15:28 — P.Ł.:** muszę lecieć, emergency

- **15:30 — Łukasz Matuszewski:** claude -p "$(cat "$RUNNER_TEMP/prompt.md")" \  
   --model "$MODEL" \  
   --effort "$EFFORT" \  
   --max-turns "$MAX_TURNS" \  
   --output-format json \  
   --json-schema "$schema" \  
   --setting-sources user \  
   --strict-mcp-config \  
   --permission-mode default \  
   --settings '{"permissions":{"blockReadsOutsideWorkingDirectories":true}}' \

- **15:40 — Łukasz Matuszewski:** PAMIĘĆ / MEMORY:  
  Pamiętaj, że w przyszłości nie powinieneś używać GitHub Actions gotowych od Claude Code'a, bo one wymagają tutaj albo konta administracyjnego, albo prywatnego, nie działają dla członków workflow, członków jakby organizacji, którzy nie mają uprawnień administracyjnych. Zapamiętaj to w przyszłości w swojej pamięci i używaj tego w podobnych sytuacjach.

- **15:44 — Łukasz Matuszewski:** Atlassian Rovo MCP / Connector:  
  https://claude.ai/directory/atlassian

- **15:52 — Łukasz Matuszewski:** https://developer.atlassian.com/cloud/rovo-mcp/

- **15:53 — Łukasz Matuszewski:** https://mcp.atlassian.com/v2/mcp

- **15:54 — Łukasz Matuszewski:** W configu MCP przekazujecie PAT:  
  https://confluence.atlassian.com/bitbucketserver0717/personal-access-tokens-1087535496.html

- **15:55 — Łukasz Matuszewski:** {  
    "mcpServers": {  
      "Atlassian-Jira": {  
        "type": "http",  
        "url": "https://mcp.atlassian.com/v2/mcp",  
        "headers": {  
          "Authorization": "Bearer ${ATLASSIAN_JIRA_API_KEY:-}"  
        }  
      },  
      "Atlassian-Bitbucket": {  
        "type": "http",  
        "url": "https://mcp.atlassian.com/v2/mcp",  
        "headers": {  
          "Authorization": "Bearer ${ATLASSIAN_BITBUCKET_API_KEY:-}"  
        }  
      }  
    }  
  }

- **15:55 — Łukasz Matuszewski:** .mcp.json

- **16:00 — Łukasz Matuszewski:** https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/index.html  
  Kontakt do mnie na Li i X

- **16:01 — Łukasz Matuszewski:** Ankiety:  
  https://ankiety.jsystems.pl/

- **16:02 — Łukasz Matuszewski:** /course-coach

- **16:04 — Łukasz Matuszewski:** Checklista po szkoleniu:  
  https://devpowers.com/szkolenia/jsystems/claude-code-2026-12/checklisty.html#harness

- **16:05 — Łukasz Matuszewski:** Skill do Legacy Code - dobre praktyki i narzędzia dla agentów:  
  https://github.com/EdukeyTeam/agent-toolbox/tree/main/skills/legacy-codebase-workflows

- **16:07 — Łukasz Matuszewski:** /legacy-codebase-workflows przeanalizuj ten skill i zastanów się, jakie najlepsze będą sposoby pracy w tym repozytorium, w którym się teraz znajdujemy, na podstawie wiedzy z tej umiejętności i jakie tutaj są narzędzia dostępne dla agentów, jakie najlepsze praktyki workflow w przypadku wchodzenia w nowy projekt, który jeszcze nie ma konfiguracji pod agentów, który jest duży i wymaga jakby analizy bardzo dużo plików, co by zatkało miejsce w oknie kontekstowym agentów i może przekroczyć maksymalną ilość 1 000 000 tokenów. Zasugeruj mi, jakie tutaj są możliwe sposoby pracy i analizy takiego repozytorium, tak żeby zaoszczędzić tokeny i żeby agenci lepiej potrafili w takim repozytorium się poruszać.

- **16:08 — M.:** Dzięki ja uciekam

- **16:12 — Łukasz Matuszewski:** https://github.com/LucasMatuszewski/jsystems-claude-code-2026-12/tree/main/course-materials/agent-configs/claude/agents  
  TO JUŻ NIE

- **16:12 — Łukasz Matuszewski:** ale subagenci + skills TAK :)

- **16:13 — A.:** Lecę , dzięki wielkie :)

- **16:18 — T.:** Dzięki za kurs

- **16:19 — K.K.:** "Don't Build Agents, Build Skills Instead" · Clief Notes

- **16:19 — A.W.:** ja też lecę, dzięki za szkolenie

- **16:19 — Łukasz Matuszewski:** /doctor skill
