1.Qual a diferença entre .atividade.destaque e .atividade .destaque?
• .atividade.destaque (sem espaço): Seleciona um único elemento que possui as duas classes ao mesmo tempo.
• .atividade .destaque (com espaço): Seleciona um elemento com a classe .destaque que está dentro (é descendente) de outro elemento que tem a classe .atividade.

2.Por que .atividade p alcança nove elementos e .atividade > p alcança seis?
• .atividade p (Seletor Descendente): Seleciona todos os parágrafos (<p>) que estejam em qualquer nível dentro de .atividade. Isso inclui tanto os que estão logo dentro dela quanto os que estão aninhados dentro de outras tags (como <div>, <article> ou <section>). Por isso ele pega 9 elementos (os 6 diretos + 3 que estão dentro de outras tags internas).
• .atividade > p (Seletor de Filho Direto): O sinal > restringe a busca apenas aos parágrafos que são filhos diretos de .atividade. Ele ignora qualquer <p> que esteja "escondido" dentro de outra tag intermediária. Por isso, ele alcança apenas 6.


3.Qual a diferença entre + e ~? O que os elementos precisam ter em comum?
• + (Seletor de Irmão Adjacente): Seleciona apenas o primeiro elemento que vem imediatamente após o outro.
	• Exemplo: h1 + p estiliza somente o primeiro <p> que estiver logo abaixo de um <h1>.
• ~ (Seletor Geral de Irmãos): Seleciona todos os elementos que vêm depois do primeiro, mesmo que haja outros elementos no meio.
	• Exemplo: h1 ~ p estiliza todos os <p> que aparecerem em qualquer lugar depois do <h1>.

4.Em input:checked + span, qual elemento recebe a formatação?
A formatação é aplicada ao elemento <span> que vem imediatamente após um <input> marcado.
• input:checked: É a condição (verifica se o checkbox ou radio button está selecionado).
• + (combinador de irmão adjacente): Indica que o alvo é o elemento vizinho logo abaixo no código HTML, no mesmo nível hierárquico.
• span: É o alvo final que efetivamente recebe os estilos CSS.

5.Por que o aviso continua azul mesmo se uma regra .recado com outra cor for movida para o final?

O aviso continua azul porque, no CSS, a especificidade dos seletores ou o uso de !important tem prioridade sobre a ordem em que as regras aparecem no arquivo.
A regra mais abaixo só vence quando ambas têm exatamente o mesmo peso. No seu caso, a regra que deixa o elemento azul provavelmente ganha por um destes motivos:

1. Maior especificidade do seletor
O navegador calcula pontos para cada tipo de seletor. Quem tiver mais pontos vence, não importa a posição no código:
• Estilo inline (style="color: blue" direto no HTML): vence quase tudo.
• ID (#aviso): vale muito mais que uma classe (.recado).
• Seletor composto (div.recado, .caixa .recado ou .recado.azul): vale mais que apenas .recado sozinho.

2. Uso de !important
Se a regra azul tiver !important (ex: color: blue !important;), ela ignora a cascata normal e bloqueia qualquer regra comum que venha depois, a menos que a nova regra também use !important com especificidade igual ou maior.

3. Conflito de propriedades (background vs background-color)
Se o "azul" for a cor de fundo e foi definido usando a propriedade abreviada background: blue;, mas a nova regra usa background-color: red;, elas funcionam, exceto se o azul for um gradiente (background-image), pois imagens de fundo ficam por cima da background-color.
