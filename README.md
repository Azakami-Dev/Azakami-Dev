<!-- Para trocar o banner, mude so o nome abaixo: teclado, dark, hacker ou grafico -->
<img src="banners/teclado.svg" alt="Azakami. Programas para Windows e jogos." width="100%">

Transformo problema de jogador em programa instalável: interface, regra de negócio, instalador e atualização automática. Desenvolvo com apoio de IA, do protótipo à versão distribuída.

<p>
<a href="#black-crow-farm-calc"><img src="assets/tecla-projetos.svg" alt="Projetos" height="44"></a>
<a href="#tecnologias"><img src="assets/tecla-tecnologias.svg" alt="Tecnologias" height="44"></a>
<a href="#contato"><img src="assets/tecla-contato.svg" alt="Contato" height="44"></a>
</p>

---

## Black Crow Farm Calc

**Aplicativo desktop que mostra se o tempo de farm em Lineage 2 está valendo a pena.** Feito para os membros da guilda Black Crow.

<img src="assets/zonas.png" alt="Aba Hunting Zones comparando o saldo líquido por hora de duas zonas com dados de exemplo" width="100%">

**O problema:** ganho por hora em MMORPG varia demais para caber numa fórmula de drop.

**A solução:** o programa usa sessões reais. O jogador registra quanto ganhou e por quanto tempo, e o app calcula pior caso, média e melhor caso, já descontando os consumíveis.

| Módulo | O que resolve |
|---|---|
| **Hunting Zones** | Compara zonas pelo saldo líquido por hora e exporta as sessões em CSV |
| **Consumíveis** | Custo por hora e quanto tempo o estoque aguenta |
| **Metas de Build** | Horas e dias até comprar um item, em três cenários |
| **Cronômetro** | Mede a sessão, dispara alarme e registra o resultado na zona |
| **Diárias** | Contagem ao vivo e reset automático diário e semanal |
| **Revenda e recompra** | Margem, lucro total e custo de reposição |

<table>
<tr>
<td width="50%"><img src="assets/cronometro.png" alt="Aba Diárias com reset do servidor e cronômetro de farm"></td>
<td width="50%"><img src="assets/metas.png" alt="Aba Metas de Build com projeção em três cenários"></td>
</tr>
</table>

<details>
<summary><b>Por dentro: decisões técnicas</b></summary>

- **Atualização automática** com `electron-updater`: verifica ao abrir, baixa em segundo plano e deixa o usuário escolher quando reiniciar.
- **Isolamento do Electron**: `contextIsolation` ligado e `nodeIntegration` desligado na janela.
- **Diagnóstico em produção**: eventos e erros do atualizador gravados em arquivo de log.
- **Dados portáteis**: backup e restauração em JSON, com os vínculos entre metas e zonas refeitos na importação.

</details>

`JavaScript` `HTML` `CSS` `Electron` · [Baixar a última versão](https://github.com/Azakami-Dev/blackcrow-updates/releases/latest)

<sub>Os prints usam dados de exemplo. Projeto de fã, sem vínculo com a NCSOFT.</sub>

---

## Macro do Balaco Baco

**Automação de teclado para Windows, com linguagem de script própria.** O usuário escreve a sequência e o programa a executa em uma ou várias janelas.

| Parte | O que foi construído |
|---|---|
| **Interpretador** | Comandos `KEY`, `TEXT`, `DELAY`, `REPEAT` e `LOOP`, com blocos aninhados e erro na linha exata |
| **Envio de teclas** | API do Windows: `PostMessage` sem foco e `SendInput` por scan code |
| **Diagnóstico** | Cada envio é conferido, e a tela explica por que o Windows recusou |
| **Licenciamento** | Ativação por PC com Supabase, uso offline e chaves de teste com prazo |
| **Painel Mestre** | Segundo programa que controla todas as instâncias abertas |

`C#` `.NET 8` `WinForms` `Win32 API` `Supabase` · [Ver o projeto](https://github.com/Azakami-Dev/BalacoBaco-)

---

## Tecnologias

| Área | Uso nos projetos |
|---|---|
| **Desktop** | C#, .NET 8, WinForms, Win32 API, Electron |
| **Interface** | HTML, CSS e JavaScript |
| **Dados** | Supabase, PostgreSQL (funções em PL/pgSQL) |
| **Entrega** | GitHub Releases, versionamento, atualização automática |
| **Processo** | Desenvolvimento assistido por IA |

## Contato

Tem uma ideia de ferramenta ou quer saber mais? Fale comigo no Discord: **`.azakami`**

Encontrou um problema no Black Crow? [Abra uma issue](https://github.com/Azakami-Dev/blackcrow-updates/issues).
