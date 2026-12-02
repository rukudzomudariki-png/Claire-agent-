<p align="center">
  <a href="https://github.com/rukudzomudariki-png/Claire-agent-">
    <img src="assets/branding/claire-banner.svg" alt="Claire" width="440" height="64">
  </a>
</p>
<p align="center">Den open source AI-kodeagent.</p>
<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.bs.md">Bosanski</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.no.md">Norsk</a> |
  <a href="README.br.md">Português (Brasil)</a> |
  <a href="README.th.md">ไทย</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.uk.md">Українська</a> |
  <a href="README.bn.md">বাংলা</a> |
  <a href="README.gr.md">Ελληνικά</a> |
  <a href="README.vi.md">Tiếng Việt</a>
</p>


---

### Installation

```bash
# Develop from source
git clone https://github.com/rukudzomudariki-png/Claire-agent-.git
cd Claire-agent-
bun install
bun run dev
```


### Desktop-app (BETA)

Claire findes også som desktop-app. Download direkte fra releases-siden eller .



### Agents

Claire har to indbyggede agents, som du kan skifte mellem med `Tab`-tasten.

- **build** - Standard, agent med fuld adgang til udviklingsarbejde
- **plan** - Skrivebeskyttet agent til analyse og kodeudforskning
  - Afviser filredigering som standard
  - Spørger om tilladelse før bash-kommandoer
  - Ideel til at udforske ukendte kodebaser eller planlægge ændringer

Derudover findes der en **general**-subagent til komplekse søgninger og flertrinsopgaver.
Den bruges internt og kan kaldes via `@general` i beskeder.

Læs mere om agents.

### Dokumentation

For mere info om konfiguration af Claire, **se vores docs**.

### Bidrag

Hvis du vil bidrage til Claire, så læs vores [contributing docs](./CONTRIBUTING.md) før du sender en pull request.

### Bygget på Claire

Hvis du arbejder på et projekt der er relateret til Claire og bruger "opencode" som en del af navnet; f.eks. "opencode-dashboard" eller "opencode-mobile", så tilføj en note i din README, der tydeliggør at projektet ikke er bygget af Claire-teamet og ikke er tilknyttet os på nogen måde.

---

**Bliv en del af vores community** Discord | X.com
