# ⏱️ Acompanhamento de Ponto (PontoFácil) - Versão 2.0 (Flexível e PWA)

Aplicativo web e móvel completo desenvolvido em **HTML5, CSS3 e JavaScript Puro (Vanilla JS)** com suporte à tecnologia **Progressive Web App (PWA)**, agora com **batidas flexíveis**, **saídas pontuais**, **ajustes retroativos com preservação de GPS**, **Painel de Configurações e Backup** e **privacidade estrita por perfil**.

---

## 🌟 O que há de novo na Versão 2.0?

1. **Flexibilidade Total de Ponto (Saídas Pontuais e Múltiplos Turnos):**
   - O expediente não é mais travado em 4 horários fixos.
   - Gestores e colaboradores podem registrar **Saídas Pontuais** (reuniões externas, visitas a clientes, almoço, consultas, assuntos particulares) e **Retornos**, quantas vezes forem necessárias no dia.
   - O motor de cálculo soma automaticamente todos os períodos trabalhados entre as entradas/retornos e as saídas.

2. **Ajustes de Ponto e Registros Retroativos:**
   - Botão **"✏️ Ajustar / Inserir Ponto"** permite corrigir ou adicionar batidas de qualquer dia (passado ou presente).
   - O sistema **mantém a geolocalização (GPS) original** registrada previamente para fins de auditoria e transparência.

3. **Privacidade e Controle de Acesso Estrito:**
   - **Colaborador Comum:** Tem acesso **apenas e exclusivamente aos seus próprios dados**, horários, justificativas e gráficos. Não visualiza o painel geral da equipe nem configurações do app.
   - **Gestor (ADM):** Tem acesso integral ao Painel da Equipe, aprovação/rejeição de atestados, espelho de ponto de todos os membros e exportação em CSV para planilhas (Excel).

4. **Painel de Configurações do App:**
   - Cadastro e edição de novos colaboradores e gestores.
   - Definição de carga horária diária personalizada.
   - **Backup e Restauração em JSON:** Baixe um arquivo com todos os dados do sistema ou importe em outro celular/computador.

---

## 🔄 Como Enviar as Atualizações para o seu GitHub

Para atualizar o seu site no GitHub e no celular com as novas funcionalidades, abra o **PowerShell** e execute apenas estes 3 comandos:

```powershell
cd "C:\Users\allan\.gemini\antigravity\scratch\acompanhamento-de-ponto"

git add .
git commit -m "feat: suporte a batidas flexiveis, saidas pontuais, painel de configuracoes e ajustes"
git push
```

O GitHub Pages atualizará o seu aplicativo em cerca de 1 minuto!
