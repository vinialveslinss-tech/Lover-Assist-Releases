# Lover Assist

Bot de automação pra Lineage 2. Detecta morte do char, clica revive, teleporta de volta pro spot e reativa auto-attack.

> ⚠️ Precisa de **chave de ativação** pra funcionar. Solicite acesso ao admin.

---

## 📥 Download

👉 **[Baixar última versão](https://github.com/vinialveslinss-tech/Lover-Assist-Releases/releases/latest)**

Ou link direto pro ZIP:
```
https://github.com/vinialveslinss-tech/Lover-Assist-Releases/releases/latest/download/LoverAssist.zip
```

---

## 🚀 Como instalar

1. Baixa o `LoverAssist.zip` da última release
2. Extrai onde quiser (ex: `C:\LoverAssist\`)
3. Roda o `LoverAssist.exe` (botão direito → Executar como administrador, ou só clica que vai pedir UAC)
4. Confirma o UAC quando o Windows perguntar
5. O modal de **ativação** vai abrir
6. Clica em **📋 Copiar HWID** e **manda o HWID pro admin**
7. O admin vai te enviar uma **chave de ativação**
8. Cola a chave no campo, clica **🔑 Ativar**
9. Pronto! Modal fecha e a GUI abre

---

## 🔧 Configuração inicial

Depois de ativar, configure pra o seu jogo:

### 1. Aba **🪟 Janela**
- Clica em **🔄 Atualizar lista**
- Seleciona a janela do L2 da sua conta
- Clica **✅ Selecionar como L2**

### 2. Aba **🔧 Sistema**
- Verifica que os 3 drivers estão **✅ rodando**
- Se não estiverem, clica **🔧 Instalar drivers** (precisa estar como Admin)

### 3. Aba **🖼 Templates**
Cropa templates **do seu server** clicando em **+ Capturar** em cada grupo:

- **Templates de morte** — recorta os botões "XP Recovery 100%", "For L-Coins 100%", "To the nearest town" ou equivalentes do seu server
- **Templates de confirmação** — recorta o botão **OK** do popup que aparece após clicar revive
- **Templates de combate ativo** (opcional, recomendado) — recorta a barra de HP do mob, ícone de combate, ou qualquer indicador único de quando o char está atacando

### 4. Aba **⚙ Configuração**
Ajusta:
- **Teclas teleporte** — quais teclas usar pra voltar ao spot (pode rotacionar entre vários: `7,8,9`)
- **Tecla attack** — qual tecla ativa o auto-attack (geralmente `z`)
- **Wait cidade** — segundos de espera após clicar revive (12s default)
- **Wait spot** — segundos de espera após teleporte (15s default)
- **Threshold morte** — sensibilidade da detecção (0.75 default)
- Clica **💾 Salvar config** quando ajustar

### 5. Inicia o bot
- Clica **▶ INICIAR BOT** (botão verde)
- Bot vai trazer L2 pra frente, mover cursor pro centro, esperar 3s
- Detecta se char está vivo ou morto e age conforme

---

## ⚠️ Avisos importantes

| ⚠️ | Detalhe |
|---|---|
| **Sistema operacional** | Apenas Windows 10/11 64-bit |
| **Internet** | Necessária pra ativar e usar (validação a cada execução) |
| **Privilégios** | Roda como Administrador (necessário pros drivers virtuais) |
| **HWID** | Chave fica vinculada ao seu PC. Trocou hardware? Precisa nova chave |
| **Antivírus** | Pode reclamar do .exe (falso positivo do PyInstaller). Adicione exceção |
| **Validade da chave** | Definida pelo admin (7 / 30 / 60 dias / infinita) |
| **Revogação** | Admin pode revogar chaves quando quiser |

---

## 🆘 Problemas comuns

### "Drivers ausentes"
- Aba Sistema → **🔧 Instalar drivers**
- Se der "Access denied", reabre o app como Administrador

### "Nenhuma janela bate com..."
- Aba Janela → **🔄 Atualizar lista** → seleciona a janela do L2

### Bot detecta mas não clica
- Aba Templates → cropa templates **do seu server** específico (não use os exemplos)
- Verifica que threshold morte está em 0.75+ (Aba Configuração)

### Bot clica mas não ativa attack
- Aumenta **Wait spot** pra 18-20s na aba Configuração
- Cropa template de combate ativo (Aba Templates) — bot vai re-tentar até detectar

### "Sem internet"
- Conecta cabo/WiFi
- Se firewall, libera o `LoverAssist.exe`

### "Esta chave foi revogada" ou "expirou"
- Solicita nova chave pro admin

---

## 📜 Versões

Veja [Releases](https://github.com/vinialveslinss-tech/Lover-Assist-Releases/releases) pra ver todas as versões.

A última versão está sempre em `/releases/latest`.

---

## 📞 Suporte

Em caso de problema:
1. Tira print da aba **📋 Log** mostrando o erro
2. Tira print da aba **🔧 Sistema** mostrando status dos drivers
3. Manda pro admin no Discord/WhatsApp

---

> Desenvolvido com ❤️ por [vinialveslinss-tech](https://github.com/vinialveslinss-tech)
