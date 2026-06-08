# Atividade: Mapeando o domínio
https://efficient-sloth-d85.notion.site/Atividade-Mapeando-o-dom-nio-38963358ffd74289b824ff73b187165d

## Gerenciamento de estoque

### Entidades
- Produto (idProduto, nome, valor, tamanho, cor)
- Estoque (idEstoque, idProduto, quantidadeMinima, quantidadeAtual)
- Alerta (idAlerta, idProduto, mensagem)
- Venda (idVenda, idProduto, quantidade, valorVenda, dtVenda)
- Ordem de compra (idOrdem, idFornecedor, idProduto)
- Fornecedor (idFornecedor, nome)

### Casos de uso
- Cadastrar produto
- Definir quantidade mínima de estoque por produto
- Rastrear produto
- Listar vendas por período
- Verificar quantidade mínima dos produtos no estoque
- Disparar alerta por email
- Disparar alerta por sistema
- Cadastrar ordem de compra
- Gerenciar ordem de compra
- Receber atualizações de fornecedores