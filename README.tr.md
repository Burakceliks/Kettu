<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lockup-horizontal-dark.svg">
    <img src="./assets/lockup-horizontal.svg" alt="Kettu" width="280">
  </picture>
</h1>

<p>
  <a href="https://github.com/KettuAI/Kettu/releases/latest"><img src="https://img.shields.io/github/v/release/KettuAI/Kettu?include_prereleases&label=release&style=flat-square&labelColor=3f3f46&color=fa5615" alt="Son sürüm"></a>
  <a href="https://github.com/KettuAI/Kettu/releases"><img src="https://img.shields.io/github/downloads/KettuAI/Kettu/total?label=downloads&style=flat-square&labelColor=3f3f46&color=15803d" alt="İndirmeler"></a>
  <a href="#install"><img src="https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20iOS%20%7C%20Android%20%7C%20Web-2563eb?style=flat-square&labelColor=3f3f46" alt="Desteklenen platformlar"></a>
  <a href="#agents"><img src="https://img.shields.io/badge/agents-48-0f766e?style=flat-square&labelColor=3f3f46" alt="48 kodlama ajanı"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/KettuAI/Kettu?style=flat-square&labelColor=3f3f46&color=71717a" alt="Lisans"></a>
  <a href="https://linux.do"><img src="https://img.shields.io/badge/LINUX-DO-ffb003?style=flat-square&labelColor=3f3f46" alt="LINUX DO"></a>
</p>

<h3>Güzellik üretkenliktir.</h3>

<p>
  <b>Claude Code</b>, <b>Codex</b>, <b>OpenCode</b>, <b>Pi</b> ve 44 farklı kodlama ajanı için tek bir yerel hissi veren çalışma tezgahı —<br>
  masaüstünüzde yan yana ve gittiğiniz her yerde cebinizde.
</p>

<p>
  <a href="#install"><b>İndir</b></a> ·
  <a href="https://app.kettu.sh">Web Uygulaması</a> ·
  <a href="https://www.kettu.sh">Web Sitesi</a> ·
  <a href="https://www.kettu.sh/docs/">Belgeler</a> ·
  <a href="https://github.com/KettuAI/relay">Kendi Barındırdığınız Relay</a> ·
  <a href="./ROADMAP.md">Yol Haritası</a> ·
  <a href="https://www.kettu.sh/community/">Topluluk</a> ·
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.webp">
    <img src="./assets/hero-light.webp" width="100%" alt="Claude Code ve Codex'i yan yana çalıştıran Kettu: solda tek tuşla onay bekleyen sözdizimi vurgulu dosya farkı, sağda ise yapılandırılmış çok adımlı soru kartı">
  </picture>
</p>

<a id="install"></a>

## İndirme ve Kurulum

Kettu ücretsiz ve açık kaynaklıdır. Kendi bilgisayarlarınızdaki ve yerel ağınızdaki her şey **hesap olmadan** çalışır.

| Platform          | Hedef ve Gereksinimler                                                                 | İndirme                                                                                                                                                                                                                                         |
| :---------------- | :------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **macOS**         | Apple silicon & Intel · İmzalı ve noter onaylı `.dmg`                                  | [**macOS için İndir**](https://www.kettu.sh/download/) · [GitHub Sürümleri](https://github.com/KettuAI/Kettu/releases/latest)                                                                                                                   |
| **Windows**       | x64 & Arm64 · `setup.exe` _(imzasız önizleme: **Ek bilgi → Yine de çalıştır** tıklayın)_ | [**Windows için İndir**](https://www.kettu.sh/download/) · [GitHub Sürümleri](https://github.com/KettuAI/Kettu/releases/latest)                                                                                                               |
| **Linux**         | x64 & Arm64 · `.AppImage` _(`libfuse2` veya Ubuntu 24.04+'da `libfuse2t64` gerektirir)_ | [**x64 `.AppImage`**](https://download.kettu.sh/latest/download/Kettu-x86_64.AppImage) · [**Arm64 `.AppImage`**](https://download.kettu.sh/latest/download/Kettu-arm64.AppImage) · [Sürümler](https://github.com/KettuAI/Kettu/releases/latest) |
| **iPhone & iPad** | Yerel SwiftUI uygulaması · iOS 18+ ve bir bilgisayarda Kettu gerektirir                | [**TestFlight'ta Açık Betaya Katıl**](https://testflight.apple.com/join/zsbFyAPQ)                                                                                                                                                               |
| **Android**       | Uygulama içi güncellemeli yerel Kotlin uygulaması · Android 8.0+                       | [**`Kettu.apk` İndir**](https://download.kettu.sh/android/latest/download/Kettu.apk)                                                                                                                                                            |
| **Web**           | Herhangi bir modern tarayıcı · Bilgisayarlarınıza her ağdan erişin                     | [**`app.kettu.sh` Aç**](https://app.kettu.sh)                                                                                                                                                                                                  |

<details>
<summary><b>Başsız (headless) sunucular, Docker ve kendi barındırdığınız relay</b></summary>

<br>

**Linux veya macOS geliştirme makinesinde arka plan servisi (daemon)** ([belgeler](https://www.kettu.sh/docs/devices/daemon/)):

```sh
curl -fsSL https://kettu.sh/install | sh
```

_(Ayrıca masaüstü uygulamasından **Settings › Hosts** altından herhangi bir SSH makinesini doğrudan ekleyebilirsiniz — Kettu orada kurulumunu otomatik olarak yapar.)_

**Docker** (`amd64` ve `arm64`, ana bilgisayar kimliğini `kettu` biriminde ve projeleri `/workspace` içinde tutar):

```sh
docker run -d --name kettu -p 4567:4567 -v kettu:/home/node -v ~/code:/workspace ghcr.io/kettuai/kettu
docker exec kettu kettu direct add <sunucu-adresiniz>:4567
docker exec -it kettu kettu pair
```

**Kendi barındırdığınız relay** ([`KettuAI/relay`](https://github.com/KettuAI/relay) — Kettu hesabı olmadan kendi uçtan uca şifreli relay ve web istemcinizi çalıştırın):

```sh
curl -fsSL https://kettu.sh/relay/install | sudo sh -s -- --domain relay.example.com
```

</details>

## Öne Çıkanlar

### Her Ajanı Kontrolünüz Altında Yan Yana Çalıştırın

- **Kendi ajanlarınızı getirin**: Makinenizde halihazırda bulunan CLI'ları, abonelikleri ve kimlik bilgilerini kullanarak 48 kodlama ajanını — Claude Code, Codex, OpenCode, Pi, Cline, DeepSeek, Google Antigravity ve daha fazlasını — yönetir.
- **Paralel bölmeler ve Git worktree'leri**: Bir pencereyi dokuz adede kadar bölmeye ayırın ve paralel oturumları Kettu'nun oluşturup temizlediği özel Git worktree'lerinde izole edin. Kenar çubuğu göstergeleri hangi oturumun çalıştığını, sizi beklediğini veya bittiğini bir bakışta gösterir.
- **Sorunsuz devir ve yönlendirme**: Bir sohbeti turlar arasında tüm bağlamı aktararak başka bir ajana devredin, çalışma ortasında bile herhangi bir yanıttan dallandırın (fork), takip komutlarını sıraya alın veya çalışan bir turu yönlendirin.
- **Şeffaf onaylar**: Herhangi bir şey çalışmadan önce sözdizimi vurgulu dosya farklarını ve işaretlenen riskli komutları inceleyin. Çok adımlı ajan sorularını yapılandırılmış seçenek kartlarında yanıtlayın ve canlı adım planlarını üst çubukta takip edin.

### Oturumun Hemen Yanında Eksiksiz Bir Çalışma Tezgahı

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/workbench-dark.webp">
    <img src="./assets/workbench-light.webp" width="100%" alt="Bir yapıt sekmesini, proje dosyalarını, git farklarını ve durumu gösteren birleşik tek satırlı yan panelin yanında bir Kettu oturumu">
  </picture>
</p>

- **Birleşik yan panel**: Dosyalar, farklar (diff), Git durumu, oturuma özel terminaller, oturum panosu, yan sohbet ve yapıtlar (artifacts) ileti dizisinin hemen yanında tek bir temiz sekme satırında yer alır.
- **Etkileşimli yapıtlar ve yayımlama**: Ajanlar sayfaları, belgeleri, slayt sunumlarını ve tuvallerı oluştururken onları önizleyin. Ajan için öğelere not ekleyin, doğrudan düzenleyin, Word veya PowerPoint'e aktarın ya da `kettu.page` üzerinde yayımlayın (özel, erişim kodlu veya herkese açık).
- **Kod, PDF ve Office önizlemeleri**: PDF'ler, Word belgeleri ve Excel elektronik tabloları için yerleşik önizlemelerin yanı sıra yanıtların içinde canlı GitHub PR ve sorun durumu rozetleriyle proje dosyalarına sekmelerde göz atın ve düzenleyin.
- **Tarayıcı, mobil simülatörler ve bilgisayar kullanımı**: Ajanların yerleşik bir tarayıcıyı kullanmasına veya iOS simülatörleri, Android emülatörleri, fiziksel telefonlar ve masaüstü uygulamalarıyla etkileşime girmesine izin verin — ve istediğiniz an kontrolü kendiniz devralın.

### Çoklu Ajan İş Akışları, Evrensel Eklentiler ve Kullanım İçgörüleri

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/workflows-dark.webp">
    <img src="./assets/workflows-light.webp" width="100%" alt="Research, Design, Plan, Build, Codex üzerinde kod incelemesi ve Ship adımlarını koordine eden görsel bir çoklu ajan iş akışı şeması">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/marketplace-dark.webp">
    <img src="./assets/marketplace-light.webp" width="100%" alt="Linear, Feishu/Lark, ntfy ve Sentry için resmi korumalı eklentilerin yanı sıra becerileri, MCP sunucularını ve iş akışlarını gösteren Kettu Marketplace">
  </picture>
</p>

- **Görsel çoklu ajan iş akışları**: Karmaşık görevleri — araştırma, tasarım, Claude Code üzerinde uygulama ve Codex üzerinde çapraz inceleme gibi — çok aşamalı akış şemaları üzerinden çalıştırın; insan inceleme kapılarında otomatik olarak duraklatın ve her etkin görev için birleşik bir **Genel Bakış (Overview)** elde edin.
- **Bir kez kurun, her ajanda kullanın**: Yerleşik **Marketplace**, korumalı Kettu eklentilerini (Linear, Feishu / Lark, Sentry, ntfy ve daha fazlası), becerileri, iş akışlarını ve tek tıkla OAuth MCP sunucularını bir araya getirir — tüm ajanlarınız arasında tek bir yerden paylaşılır.
- **Rutinler ve plan limiti halkaları**: Yinelenen ajan çalıştırmalarını **Routines** olarak zamanlayın ve **Usage** ızgarasında her hesaptaki token kullanımını, günlük maliyetleri ve gerçek zamanlı abonelik hız sınırı pencerelerini izleyin.

### Gittiğiniz Her Yerde — Uçtan Uca Şifreli

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/mobile-dark.webp">
    <img src="./assets/mobile-light.webp" width="100%" alt="iOS ve Android'de yerel olarak çalışan Kettu: çoklu bilgisayar oturum gelen kutusu, satır içi kod farkı onayı ve mobilde yapılandırılmış ajan soruları">
  </picture>
</p>

- **Yerel iOS ve Android uygulamaları**: Sizi bekleyen istekler en üstte görünecek şekilde her bilgisayarın oturumlarını cebinizde taşıyın. Kilit ekranı bildirimleri dahil olmak üzere her yerden düzenlemeleri onaylayın, soruları yanıtlayın, yapıtları inceleyin veya yeni görevler başlatın.
- **Herhangi bir tarayıcı, yerel ağ veya SSH**: Port yönlendirme veya VPN olmadan [`app.kettu.sh`](https://app.kettu.sh) üzerinden bağlanın, hesap olmadan bir QR koduyla Wi-Fi / Tailscale / SSH üzerinden doğrudan eşleştirin veya başka bir masaüstü Kettu örneğini bağlayın.
- **Kendi barındırabileceğiniz relay**: Sıkı uyumluluk veya tam altyapı sahipliğine mi ihtiyacınız var? Web istemcisini de sunan tek bir Go ikili dosyası veya Docker konteyneri olan [`kettu-relay`](https://github.com/KettuAI/relay)'i tek bir komutla kendi sunucunuzda dağıtın.
- **Yerel öncelikli gizlilik**: Kodunuz, oturumlarınız ve ajan kimlik bilgileriniz kendi makinelerinizde kalır. Kettu sohbetleriniz veya kullanımınız hakkında hiçbir telemetri toplamaz ve her uzak bağlantı uçtan uca şifrelenir, böylece relay'ler yalnızca okuyamadıkları şifreli metinleri iletir. _(İndirme sayıları sürüm, işletim sistemi, bölge ve IP bilgilerini kaydeder; kapsam dışında kalmak için **Settings › About › Download source** ayarını **GitHub only** olarak değiştirin.)_

<a id="agents"></a>

## Desteklenen Ajanlar

Kettu; Claude Code, Codex, OpenCode, Pi, Cline ve DeepSeek Harness ile yerel SDK'ları ve sunucuları üzerinden derinlemesine bütünleşir ve Agent Client Protocol (ACP) üzerinden 42 ek aracı (harness) destekler.

<details>
<summary><b>Desteklenen 48 ajanın tamamını görüntüle</b></summary>

<br>

|                                                                     |                                                                             |                                                       |                                                                                     |
| :------------------------------------------------------------------ | :-------------------------------------------------------------------------- | :---------------------------------------------------- | :---------------------------------------------------------------------------------- |
| [Claude Code](https://github.com/anthropics/claude-code)            | [Codex](https://github.com/openai/codex)                                    | [OpenCode](https://opencode.ai)                       | [Pi](https://pi.dev)                                                                |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | [fast-agent](https://fast-agent.ai)                                         | [Minion Code](https://github.com/femto/minion-code)   | [Auggie CLI](https://github.com/augmentcode/auggie)                                 |
| [Codebuddy Code](https://www.codebuddy.cn/cli/)                     | [DeepAgents](https://docs.langchain.com/oss/javascript/deepagents/overview) | [DimCode](https://dimagent.cn/)                       | [Dirac](https://dirac.run)                                                          |
| [GLM Agent](https://github.com/stefandevo/glm-acp-agent)            | [Nova](https://www.compassap.ai/portfolio/nova.html)                        | [Qoder CLI](https://qoder.com)                        | [siGit Code](https://github.com/getsigit/sigit)                                     |
| [Agoragentic](https://agoragentic.com)                              | [Autohand Code](https://www.autohand.ai/cli/)                               | [Cursor](https://cursor.com/docs/cli/acp)             | [Kimi Code CLI](https://moonshotai.github.io/kimi-cli/)                             |
| [Amp](https://ampcode.com)                                          | [goose](https://block.github.io/goose/)                                     | [Kilo Code](https://kilo.ai)                          | [Gemini CLI](https://github.com/google-gemini/gemini-cli)                           |
| [GitHub Copilot](https://github.com/github/copilot-cli)             | [Qwen Code](https://github.com/QwenLM/qwen-code)                            | [Grok](https://x.ai/cli)                              | [Cline](https://cline.bot/cli)                                                      |
| [Factory Droid](https://factory.ai/product/cli)                     | [OMP (Oh My Pi)](https://omp.sh)                                            | [Hermes Agent](https://hermes-agent.nousresearch.com) | [Muse Code](https://dev.meta.ai)                                                    |
| [CodeWhale](https://codewhale.net)                                  | [Bob](https://bob.ibm.com)                                                  | [MiniMax Code](https://agent.minimax.io)              | [Harn](https://harnlang.com)                                                        |
| [Kimchi](https://kimchi.dev)                                        | [Google Antigravity](https://antigravity.google)                            | [Devin](https://docs.devin.ai/cli)                    | [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-cli) |
| [Corust Agent](https://corust.ai)                                   | [crow-cli](https://github.com/crow-cli/crow-cli)                            | [Junie](https://junie.jetbrains.com)                  | [Mistral Vibe](https://github.com/mistralai/mistral-vibe)                           |
| [Poolside](https://poolside.ai)                                     | [Stakpak](https://stakpak.dev)                                              | [VT Code](https://github.com/vinhnx/VTCode)           | [Qoder CN](https://qoder.cn)                                                        |

</details>

Kullandığınız bir ajan eksik mi? [Bir issue açarak talep edin](https://github.com/KettuAI/Kettu/issues/new/choose).

## Açık Kaynak Ekosistemi

| Depo                                                          | Açıklama                                                                                             |
| :------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| [**KettuAI/Kettu**](https://github.com/KettuAI/Kettu)         | Masaüstü çalışma tezgahı (macOS, Windows, Linux), başsız arka plan servisi (daemon) ve web istemcisi |
| [**KettuAI/relay**](https://github.com/KettuAI/relay)         | Uçtan uca şifreli uzaktan erişim için hafif, kendi barındırabileceğiniz Go relay sunucusu (`kettu-relay`) |
| [**KettuAI/plugins**](https://github.com/KettuAI/plugins)     | Kettu Marketplace'te yayımlanan resmi korumalı eklentiler (`@kettu-labs`)                            |
| [**KettuAI/workflows**](https://github.com/KettuAI/workflows) | Kettu Marketplace için resmi çoklu ajan iş akışı tanımları                                           |
| [**KettuAI/themes**](https://github.com/KettuAI/themes)       | Topluluk ve resmi renk temaları kataloğu                                                             |

## Katkıda Bulunanlar

<!-- contributors:start -->

Kettu'yu şekillendirmeye yardımcı olan herkese — ister birleştirilmiş pull request'lerle ister kabul edilen hata bildirimleri, fikirler ve geri bildirimlerle — teşekkür ederiz.

<p>
  <a href="https://github.com/Amigoer" title="@Amigoer"><img src="https://avatars.githubusercontent.com/u/266790742?v=4&amp;s=96" width="48" height="48" alt="@Amigoer"></a>
  <a href="https://github.com/xiaolfeng" title="@xiaolfeng"><img src="https://avatars.githubusercontent.com/u/49605873?v=4&amp;s=96" width="48" height="48" alt="@xiaolfeng"></a>
  <a href="https://github.com/Yezh1i" title="@Yezh1i"><img src="https://avatars.githubusercontent.com/u/69754879?v=4&amp;s=96" width="48" height="48" alt="@Yezh1i"></a>
  <a href="https://github.com/akatsukiro" title="@akatsukiro"><img src="https://avatars.githubusercontent.com/u/69096852?v=4&amp;s=96" width="48" height="48" alt="@akatsukiro"></a>
  <a href="https://github.com/isyuah" title="@isyuah"><img src="https://avatars.githubusercontent.com/u/75621475?v=4&amp;s=96" width="48" height="48" alt="@isyuah"></a>
  <a href="https://github.com/kinhangliew-debug" title="@kinhangliew-debug"><img src="https://avatars.githubusercontent.com/u/278300695?v=4&amp;s=96" width="48" height="48" alt="@kinhangliew-debug"></a>
  <a href="https://github.com/NKUlpj" title="@NKUlpj"><img src="https://avatars.githubusercontent.com/u/33405631?v=4&amp;s=96" width="48" height="48" alt="@NKUlpj"></a>
  <a href="https://github.com/Ne1ther" title="@Ne1ther"><img src="https://avatars.githubusercontent.com/u/62560461?v=4&amp;s=96" width="48" height="48" alt="@Ne1ther"></a>
  <a href="https://github.com/jintongxu" title="@jintongxu"><img src="https://avatars.githubusercontent.com/u/103946808?v=4&amp;s=96" width="48" height="48" alt="@jintongxu"></a>
  <a href="https://github.com/javalover123" title="@javalover123"><img src="https://avatars.githubusercontent.com/u/9191388?v=4&amp;s=96" width="48" height="48" alt="@javalover123"></a>
  <a href="https://github.com/jkoe86710" title="@jkoe86710"><img src="https://avatars.githubusercontent.com/u/64240991?v=4&amp;s=96" width="48" height="48" alt="@jkoe86710"></a>
  <a href="https://github.com/maysilence" title="@maysilence"><img src="https://avatars.githubusercontent.com/u/16949593?v=4&amp;s=96" width="48" height="48" alt="@maysilence"></a>
  <a href="https://github.com/liuchaowei666" title="@liuchaowei666"><img src="https://avatars.githubusercontent.com/u/50174024?v=4&amp;s=96" width="48" height="48" alt="@liuchaowei666"></a>
  <a href="https://github.com/AlkaidSTART" title="@AlkaidSTART"><img src="https://avatars.githubusercontent.com/u/187945480?v=4&amp;s=96" width="48" height="48" alt="@AlkaidSTART"></a>
  <a href="https://github.com/Ariember" title="@Ariember"><img src="https://avatars.githubusercontent.com/u/353203063?v=4&amp;s=96" width="48" height="48" alt="@Ariember"></a>
  <a href="https://github.com/Elijah-s" title="@Elijah-s"><img src="https://avatars.githubusercontent.com/u/37809294?v=4&amp;s=96" width="48" height="48" alt="@Elijah-s"></a>
  <a href="https://github.com/ShaoClean" title="@ShaoClean"><img src="https://avatars.githubusercontent.com/u/98806795?v=4&amp;s=96" width="48" height="48" alt="@ShaoClean"></a>
  <a href="https://github.com/songxff" title="@songxff"><img src="https://avatars.githubusercontent.com/u/45144833?v=4&amp;s=96" width="48" height="48" alt="@songxff"></a>
  <a href="https://github.com/kcyu1010" title="@kcyu1010"><img src="https://avatars.githubusercontent.com/u/61038643?v=4&amp;s=96" width="48" height="48" alt="@kcyu1010"></a>
  <a href="https://github.com/Kongbai333" title="@Kongbai333"><img src="https://avatars.githubusercontent.com/u/37366340?v=4&amp;s=96" width="48" height="48" alt="@Kongbai333"></a>
  <a href="https://github.com/KubaZzZo" title="@KubaZzZo"><img src="https://avatars.githubusercontent.com/u/166571178?v=4&amp;s=96" width="48" height="48" alt="@KubaZzZo"></a>
  <a href="https://github.com/Leochens" title="@Leochens"><img src="https://avatars.githubusercontent.com/u/30434852?v=4&amp;s=96" width="48" height="48" alt="@Leochens"></a>
  <a href="https://github.com/RainGoal" title="@RainGoal"><img src="https://avatars.githubusercontent.com/u/60003677?v=4&amp;s=96" width="48" height="48" alt="@RainGoal"></a>
  <a href="https://github.com/sunCloud998" title="@sunCloud998"><img src="https://avatars.githubusercontent.com/u/9360490?v=4&amp;s=96" width="48" height="48" alt="@sunCloud998"></a>
  <a href="https://github.com/kinhangliew" title="@kinhangliew"><img src="https://avatars.githubusercontent.com/u/51354130?v=4&amp;s=96" width="48" height="48" alt="@kinhangliew"></a>
  <a href="https://github.com/FESSXX" title="@FESSXX"><img src="https://avatars.githubusercontent.com/u/61973690?v=4&amp;s=96" width="48" height="48" alt="@FESSXX"></a>
  <a href="https://github.com/w-bytes" title="@w-bytes"><img src="https://avatars.githubusercontent.com/u/85439665?v=4&amp;s=96" width="48" height="48" alt="@w-bytes"></a>
  <a href="https://github.com/xhbs" title="@xhbs"><img src="https://avatars.githubusercontent.com/u/46599615?v=4&amp;s=96" width="48" height="48" alt="@xhbs"></a>
  <a href="https://github.com/xing-skyline" title="@xing-skyline"><img src="https://avatars.githubusercontent.com/u/38876141?v=4&amp;s=96" width="48" height="48" alt="@xing-skyline"></a>
</p>

<!-- contributors:end -->

## Topluluk ve Katkıda Bulunma

- **Sorunlar ve geri bildirim**: Herhangi bir dilde bir [issue](https://github.com/KettuAI/Kettu/issues/new/choose) açın veya uygulama içinden **Help › Report a Problem…** seçeneğini kullanın.
- **Topluluk**: [kettu.sh/community](https://www.kettu.sh/community/) üzerinden kullanıcı grubuna katılın.
- **Geliştirme ve güvenlik**: Kaynak koddan derlemek için [CONTRIBUTING.md](./CONTRIBUTING.md) dosyasına, güvenlik açıklarını özel olarak bildirmek için [SECURITY.md](./SECURITY.md) dosyasına bakın.

## Lisans

[AGPL-3.0](./LICENSE) ([LICENSE-EXCEPTION](./LICENSE-EXCEPTION) içindeki affectUI istisnası ile). [`packages/plugin-api`](./packages/plugin-api) içindeki eklenti API türleri ve örnekleri [MIT](./packages/plugin-api/LICENSE) altında lisanslanmıştır.
