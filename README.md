# Ka Sedan

App Android de **controle pessoal do Ford Ka Sedan 1.5 Sigma (2015)**: registra abastecimentos e manutenções,
calcula consumo real, custo por km e custo total do carro (combustível + manutenção + seguro + IPVA) e avisa
quando uma manutenção está chegando.

Feito para uso pessoal, sem conta, sem internet e sem anúncios: os dados ficam só no celular.

![Telas do app](docs/preview.png)

> Pré-visualização interativa das telas (dados de exemplo): [`docs/preview.html`](docs/preview.html).
> Baixe o arquivo e abra no navegador.

## Tela

![Painel — consumo, custos e alertas](screenshots/01-painel.png)

## Recursos

- **Painel** com odômetro estimado, consumo médio (km/L), custo por km e **autonomia restante** do tanque.
- **Gráficos**: consumo por abastecimento, gastos mensais (combustível × manutenção), km rodados por mês e
  preço por litro ao longo do tempo (gasolina e etanol).
- **Abastecimentos**: tanque cheio ou parcial, edição e busca no histórico. O consumo é calculado só entre
  abastecimentos com tanque cheio.
- **Manutenção** por item (óleo, filtros, velas, freios, correia dentada...), com alertas de vencido/próximo e
  opção de registrar só a **km aproximada** quando a data não é conhecida.
- **Checklist** de verificações caseiras (óleo, arrefecimento, pneus, bateria, luzes...) com histórico.
- **Estimativa de gasto** do trajeto (semanal e mensal) e comparação **gasolina × etanol**.
- **Custo total** mensal e anual, incluindo seguro e IPVA.
- **Ficha técnica** e consumo oficial (INMETRO) do Ka Sedan 1.5.
- **Backup** em `.json` pelo menu de compartilhar do Android (exportar e importar).

## Como funciona

O app é uma página web (HTML, CSS e JavaScript puros) empacotada como APK pelo
[Capacitor](https://capacitorjs.com) e executada num WebView nativo. Os registros são gravados no
`localStorage` do próprio app, então funcionam 100% offline.

- **Consumo (km/L)** = (odômetro atual − odômetro do tanque cheio anterior) ÷ litros abastecidos desde então.
- **Autonomia** = (litros do último tanque cheio − km rodados desde então ÷ consumo médio) × consumo médio.
- **Alertas**: próxima troca = km da última troca registrada + intervalo do item; avisa quando faltam
  1.000 km ou menos e quando vence.
- **Gasolina × etanol**: o etanol compensa quando custa até ~70% do preço da gasolina.
- **Custo total** = média mensal de combustível + média mensal de manutenção + (seguro + IPVA) ÷ 12.

## 1. Compilar

**Pelo GitHub (sem instalar nada no PC)**

1. Aba **Actions → Build APK → Run workflow** (também roda a cada push na branch principal).
2. Ao terminar, baixe o artefato **ka-sedan-apk** (contém `app-debug.apk`).

**No PC (Android Studio ou linha de comando)**

1. Requisitos: Node 22+, JDK 21 e Android SDK 36.
2. Clone o repositório e instale as dependências: `npm install`.
3. Sincronize o app web com o projeto Android: `npx cap sync android`.
4. Gere o APK: `cd android` e `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).
5. O arquivo sai em `android/app/build/outputs/apk/debug/app-debug.apk`.

Para alterar o app, edite `www/index.html` e rode `npx cap sync android` antes de recompilar.

## 2. Instalar no celular

1. Copie o `app-debug.apk` para o aparelho (cabo, Drive, WhatsApp...).
2. Abra o arquivo e permita **"Instalar apps de fontes desconhecidas"** para o app que você usou para abri-lo.
3. Abra o **Ka Sedan**. Ele não exibe pedidos de permissão.
4. No primeiro uso, registre um abastecimento com tanque cheio; o consumo aparece a partir do segundo.

## 3. Limitações (leia)

- **Os dados ficam só no aparelho.** Desinstalar o app, limpar os dados dele ou trocar de celular apaga tudo:
  use **Exportar backup** de vez em quando.
- Consumo, autonomia e custo total são **estimativas**; com poucos registros a margem de erro é grande.
- O intervalo da **correia dentada** (160.000 km na 1ª troca, depois 80.000 km ou 72 meses) vem de relatos de
  usuários e **não é oficial**. Confirme no manual do proprietário ou na concessionária.
- Os intervalos de manutenção são referências (a troca de óleo vem configurada em 5.000 km) e **não substituem**
  o manual do veículo.
- O APK sai assinado com a chave de **debug**: serve para uso pessoal, não para a Play Store.
- Os preços de combustível da aba Estimativa são valores digitados por você; o app não consulta a internet.

## 4. Perdi os dados ou troquei de celular

1. No celular antigo: **Painel → Exportar backup** e salve o `.json` (Drive, e-mail, WhatsApp...).
2. No novo: instale o APK e use **Painel → Importar backup**, escolhendo o arquivo.
3. Sem backup não há como recuperar: não existe servidor nem nuvem.

## Estrutura do código

| Arquivo | Função |
|---|---|
| `www/index.html` | App completo: painel, registros, gráficos, estimativas, ficha técnica e backup |
| `capacitor.config.json` | Configuração do Capacitor (id do app, cor de fundo, barras do sistema) |
| `android/` | Projeto Android gerado pelo Capacitor (manifesto, ícones, Gradle) |
| `.github/workflows/build-apk.yml` | Compila o APK no GitHub Actions |
| `docs/preview.html` | Pré-visualização interativa com dados de exemplo |
| `docs/preview.png` | Imagem das telas usada neste README |

## Tecnologias

HTML, CSS e JavaScript puros (sem frameworks e sem dependências em tempo de execução) ·
Capacitor 8 (plugins Filesystem e Share) · Android SDK 36 (minSdk 24) · Gradle 8.14 · JDK 21 · GitHub Actions.

## Licença

[MIT](LICENSE) © 2026 Edelvan Chagas
