<p align="center">
  <img src="img/00-capa.png" alt="Chaveiro: cofre de senhas da equipe com criptografia de ponta a ponta" width="100%">
</p>

<p align="center">
  <b>Cofre de senhas para equipes, com criptografia de ponta a ponta, login Microsoft e hospedagem no Azure.</b><br>
  Projeto de <a href="https://www.linkedin.com/in/SEU-PERFIL">Saymon Cunha</a> · código-fonte fechado · esta página é a vitrine do produto
</p>

---

<p align="center">
  <img src="img/chaveirinho.gif" alt="Tela de entrada: o chaveiro com a logo da empresa segue o mouse como um ímã" width="760">
  <br><sub>A tela de entrada tem um chaveirinho com a logo da empresa. Ele fica pendurado na chave e segue o mouse como um ímã.</sub>
</p>

## O problema

Muita equipe de TI ainda guarda os acessos dos clientes (servidores, RDP, TeamViewer, bancos de dados, painéis) numa **planilha compartilhada**. Quem tem o arquivo tem tudo, não dá para saber quem viu o quê, e quando alguém sai da empresa a planilha vai junto.

O **Chaveiro** substitui essa planilha por um cofre web. Ele importa a própria planilha do Excel e já organiza tudo por estado e cliente. As senhas são cifradas no navegador e o servidor nunca as vê em texto puro.

## O que ele faz

| | |
| --- | --- |
| **Criptografia de ponta a ponta** | AES-256-GCM e RSA-OAEP no navegador (Web Crypto). Quem administra o servidor também não consegue ler as senhas. |
| **Entrar com a Microsoft** | Login com a conta corporativa (Microsoft Entra ID). Só entra quem é do domínio da empresa, e convidados externos são recusados. |
| **Importa a planilha do Excel** | Lê o `.xlsx` direto no navegador, todas as abas, entende células mescladas e leva colunas extras para as observações. |
| **Cofres compartilhados** | Níveis de acesso por cofre (dono, edita, só visualiza), com atualização em tempo real para quem está com ele aberto. |
| **Um clique para copiar** | Usuário, senha, host e comando de conexão pronto (`mstsc`, `ssh`). A área de transferência é limpa sozinha depois de 30 s. |
| **Atividade e alertas** | Quem viu, copiou ou alterou cada senha. Força bruta, 2FA errado e sessão suspeita geram alerta na hora. |
| **Versões** | Histórico de cada acesso, com opção de restaurar. |
| **2FA e navegador confiável** | TOTP (Authenticator) com a opção "lembrar este navegador por 30 dias". |
| **Sua marca** | A logo da empresa vai no chaveirinho da tela de entrada e é configurada pelo próprio painel. |
| **Tema escuro e claro** | Também funciona no celular. |

## Segurança em primeiro lugar

```mermaid
flowchart LR
  S["senha mestra"] -->|"PBKDF2-SHA256<br/>600 mil iterações"| K["512 bits"]
  K --> C["chave de cifra<br/>(nunca sai do navegador)"]
  K --> L["chave de login<br/>(servidor guarda só o scrypt)"]
  C --> P["chave privada RSA-3072<br/>da pessoa"]
  P --> V["chave AES-256<br/>de cada cofre"]
  V --> I["cada acesso<br/>AES-256-GCM"]
```

- **O servidor só guarda dados cifrados.** Até os nomes dos cofres são cifrados.
- **Content Security Policy rígida:** nenhum script, fonte ou imagem de fora, e nenhum `innerHTML` com dado do usuário.
- **Sessão em cookie** `HttpOnly` + `SameSite=Strict`, com proteção anti-CSRF e limite de tentativas por IP.
- **O servidor não revela** se um e-mail está cadastrado.
- **Upload de logo verificado:** o tipo real do arquivo é conferido e SVG com script é recusado. A logo é servida em sandbox.
- **Auditoria de segurança** baseada no OWASP Top 10 (autorização endpoint por endpoint, XSS, dependências e infraestrutura). Resultado: **nenhum achado crítico ou alto**.
- **Monitoramento contínuo:** eventos de segurança viram logs estruturados no Azure, com regras de alerta por e-mail.

## Arquitetura na nuvem

<p align="center"><img src="img/12-arquitetura.png" alt="Arquitetura no Azure" width="100%"></p>

- **Azure Container Apps** com escala a zero: sem VM para manter e custo perto de zero fora do horário de uso.
- **Microsoft Entra ID** na frente (Easy Auth): o login corporativo acontece antes de a requisição chegar ao app.
- **SQLite + Litestream:** o banco é replicado continuamente para o **Blob Storage** e restaurado sozinho quando o contêiner sobe.
- **GitHub Actions** gera a imagem Docker a cada push. A atualização desliga a versão antiga antes de subir a nova, para nunca haver dois processos gravando no banco.
- **Application Insights + Log Analytics + Azure Monitor:** telemetria leve, sem dependências, e alertas de segurança e disponibilidade.
- **Azure Key Vault** com RBAC para os segredos do app (em implantação).
- **LGPD:** a telemetria não leva senha nem conteúdo de cofre, e o volume de logs tem limite diário.

## Tecnologias

**Backend:** Node.js 22 · Express · SQLite nativo do Node (`node:sqlite`) · scrypt · TOTP
**Frontend:** JavaScript puro em módulos ES, **sem framework e sem etapa de build** · Web Crypto API · leitor de `.xlsx` próprio
**Infra:** Docker · Azure Container Apps · Entra ID · Blob Storage · Litestream · Application Insights · Azure Monitor · Key Vault · GitHub Actions · GHCR

Só **2 dependências de runtime** no projeto todo, o que deixa bem menos superfície para ataques na cadeia de dependências.

## Galeria

| Lista por estado e cliente | Acesso aberto, pronto para copiar |
| --- | --- |
| ![Lista](img/02-lista.png) | ![Acesso](img/03-acesso.png) |
| **Importação da planilha do Excel** | **Atividade com tentativas de login erradas** |
| ![Importar](img/06-importar.png) | ![Atividade](img/05-atividade.png) |
| **Logo da empresa no chaveirinho** | **Gerador de senhas** |
| ![Aparência](img/07-aparencia.png) | ![Gerador](img/04-gerador.png) |
| **Tema claro** | **Tela de entrada** |
| ![Tema claro](img/09-claro.png) | ![Entrada](img/01-entrada.png) |

<p align="center">
  <img src="img/10-celular-entrada.png" alt="Celular: entrada" width="260">
  &nbsp;&nbsp;
  <img src="img/11-celular-lista.png" alt="Celular: lista" width="260">
</p>

<sub>Todas as telas usam dados fictícios.</sub>

## Quer usar na sua empresa?

O código-fonte não é público. Se você quer o Chaveiro na sua equipe, com a sua logo e hospedado no seu Azure, fale comigo pelo [LinkedIn](https://www.linkedin.com/in/SEU-PERFIL).

---

<sub>© 2026 Saymon Cunha. Todos os direitos reservados. Este repositório contém apenas material de divulgação. Nenhuma parte do software é licenciada por meio dele.</sub>
