# Nexus PDV · Simulador de implantação de terminais

Experimente a configuração de um ponto de venda antes da instalação. A demonstração recria o fluxo de preparação do Nexus PDV com hardware e rede fictícios.

![Prévia de Nexus PDV](preview.png)

## Como executar

Em **Code → Download ZIP**, baixe e extraia o projeto. Abra `index.html` em um navegador moderno. Não é preciso instalar pacotes, iniciar servidor ou conceder permissões.

## Roteiro de demonstração

1. Informe a loja 42 e o terminal 23. O plano gera **L0042-PDV23** e **192.0.2.123**.
2. No modo **Avançado**, escolha HD, IDE, Legacy e 512 MB. Confira o perfil leve.
3. Escolha **Disco ausente** para bloquear a simulação e baixe o relatório JSON com o motivo.
4. Restaure o exemplo e simule as cinco etapas até a validação. Experimente cancelar e reiniciar.

A rede de documentação 192.0.2.0/24 usa o número do terminal mais 100 no último octeto. O limite de 154 terminais e as opções de particionamento são regras deste cenário fictício.

## Implementação e testes

A interface usa HTML, CSS responsivo e JavaScript sem dependências. O arquivo `index.html` contém a lógica de simulação, os controles e os testes. A apresentação está em `style.css`.

Abra **Validação da demonstração** e clique em **Executar testes**. Os três casos devem apresentar ✓. Recarregue a página para reiniciar o cenário.

## Limites

O aplicativo não é uma ISO. Não lê dispositivos, não executa comandos, não altera partições e não configura redes. O resultado não comprova compatibilidade de hardware real.

**Douglas dos Santos Freitas** · [MasterSabre](https://github.com/MasterSabre)
