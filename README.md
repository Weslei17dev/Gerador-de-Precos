# Gerador de Valor Conta e Valor Ajuste

## 📖 Visão Geral
O **Gerador de Valor Conta e Valor Ajuste** é uma aplicação web em arquivo único (HTML/CSS/JS) que roda inteiramente de forma local no navegador do usuário. Ele recebe uma planilha CSV contendo produtos e valores, aplica cálculos matemáticos configuráveis (valor conta) e regras de arredondamento (valor ajuste), e permite exportar o resultado final em um novo CSV. 

**Nenhum dado é enviado para a internet**, garantindo total privacidade e velocidade.

---

## ✨ Funcionalidades Principais
* **Leitura de CSV:** Processador nativo em JavaScript que lida com separação por vírgulas e aspas duplas de planilhas exportadas do Excel ou Google Sheets.
* **Identificação Inteligente:** Tenta adivinhar automaticamente quais colunas representam o "produto" e o "valor" lendo o cabeçalho.
* **Cálculo Flexível (Valor Conta):**
  * Acréscimo percentual (ex: +50%).
  * Multiplicador direto (ex: x 1.5).
  * Fórmulas matemáticas personalizadas (ex: `(valor + 20) * 1.3`).
* **Arredondamento Inteligente (Valor Ajuste):**
  * Terminar em um dígito específico (ex: sempre terminar em 9).
  * Múltiplo de um valor (ex: arredondar para o múltiplo de 10 mais próximo).
  * Casas decimais (ex: arredondar para 2 casas).
* **Busca em Tempo Real:** Filtro rápido para encontrar produtos específicos na tabela gerada.
* **Exportação:** Geração e download de um novo arquivo `.csv` com os dados processados.

---

## 🏗️ Estrutura do Código

A aplicação foi construída utilizando Vanilla Web Technologies (sem frameworks externos) para facilitar a manutenção e garantir que funcione com um simples clique duplo no arquivo `.html`.

### HTML (Interface)
A interface é dividida em painéis progressivos que só aparecem conforme as etapas são concluídas:
1. **Carregar arquivo:** Zona de arrastar e soltar (Drag & Drop) e input de arquivo.
2. **Configurações:** Oculto por padrão; exibe as opções de cálculo e formatação após a leitura do arquivo.
3. **Tabela de Resultados:** Exibe a visualização dos dados processados e a barra de pesquisa.

### CSS (Estilização)
* **Variáveis CSS (`:root`):** As cores e tons da interface estão centralizados no topo do arquivo para facilitar a alteração do tema visual.
* **Design Responsivo:** A tabela e os campos de texto se adaptam a telas menores.

### JavaScript (Lógica)
O script gerencia o estado da aplicação em variáveis globais (`LINHAS_BRUTAS`, `CABECALHOS`, `DADOS_RESULTADO`) e manipula o DOM diretamente. Principais funções:

* `lidarComArquivo(arquivo)`: Inicia a leitura do arquivo usando a API `FileReader`.
* `processarCSV(texto)`: Faz o *parse* (análise) do texto bruto do CSV, convertendo-o em uma matriz.
* `converterParaNumero(stringValor)`: Limpa a string de valor financeiro recebida no CSV e converte para o formato numérico suportado pelo JavaScript.
* `criarFuncaoConta()`: Usa metaprogramação (`new Function()`) para transformar a string digitada em uma função matemática real em tempo de execução.
* `criarFuncaoAjuste()`: Retorna uma função de arredondamento dinamicamente baseada nas opções escolhidas.
* `formatarExibicaoNumero()`: Formata os valores de volta para texto antes da exibição ou exportação.

---

## 🚀 Como Usar (Passo a Passo)

1. **Abra o arquivo:** Dê um clique duplo no arquivo `.html` para abri-lo no seu navegador de preferência.
2. **Envie os dados:** Arraste um arquivo `.csv` válido contendo as colunas de produtos e valores, e solte na área pontilhada.
3. **Confira o mapeamento:** Verifique se o sistema selecionou as colunas corretas para "Produto" e "Valor". Caso contrário, altere manualmente nos menus suspensos.
4. **Configure a Regra de Negócio:**
   * Defina como o valor base será alterado (porcentagem, multiplicação ou fórmula).
   * Escolha como você quer que o valor final seja visualmente ajustado.
   * Defina a formatação de exibição (ex: inserir "R$" e casas decimais).
5. **Gere os Resultados:** Clique no botão **"Aplicar e gerar tabela"**.
6. **Exporte:** Clique em **"Baixar CSV com o resultado"** para salvar a nova planilha em sua máquina.
