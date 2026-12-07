# Agenda Paroquial · Paróquia Sagrado Coração de Jesus (Paragominas-PA)

Site com os horários de missa, os avisos da semana e os eventos da Igreja Matriz da Paróquia Sagrado Coração de Jesus, em Paragominas-PA (Diocese de Bragança do Pará).

Projeto de Extensão I do curso de Engenharia de Software (Bacharelado), no Programa de Ação e Difusão Cultural.
Desenvolvido por **Raphael Soares Silveira**.

## O problema

Os horários e as mudanças de última hora (missa cancelada, transferida ou com horário especial) não tinham um lugar fixo de consulta. Quem procurava no Google ou em sites de horários de missa podia encontrar informações desatualizadas.

## A solução

- **Site estático** (HTML, CSS e JavaScript, sem dependências), publicado de graça no GitHub Pages e pensado para o celular.
- **Planilha Google como fonte dos dados.** A PASCOM atualiza horários, avisos e eventos pelo celular, e o site lê a planilha a cada acesso. Ninguém precisa mexer no código.
- **QR Code** na porta e no mural da igreja, apontando para o site.

Funcionalidades:
- Próxima missa calculada pelo dia e pela hora de Paragominas.
- Avisos da semana: missa cancelada, alterada, extra ou recado informativo.
- Programação dos próximos 7 dias, com os avisos já aplicados.
- Convites para celebrações especiais e eventos.
- Festividades (padroeiro, Círio), vida paroquial, contatos e links das outras paróquias de Paragominas.
- Se a planilha não carregar, o site mostra os horários fixos e um aviso.

## Como configurar a planilha

1. Importe `Planilha_Agenda_Paroquial.xlsx` no Google Planilhas: **Arquivo › Importar**, na conta Google da paróquia.
2. Em **Arquivo › Configurações**, deixe a localidade como **Brasil**.
3. Clique em **Compartilhar** e escolha **Qualquer pessoa com o link: Leitor**. Só quem a PASCOM convidar como **Editor** pode alterar.
4. Copie o ID da planilha, que é o trecho entre `/d/` e `/edit` no endereço dela.
5. Em `index.html`, preencha `const PLANILHA_ID = "...";` com esse ID.

As abas **Horários**, **Avisos** e **Eventos** devem manter o nome e a primeira linha (títulos). A aba **Como usar** explica o preenchimento.

## Tecnologias

HTML5 · CSS3 · JavaScript (ES2020) · Google Planilhas (endpoint de consulta em CSV) · GitHub Pages
