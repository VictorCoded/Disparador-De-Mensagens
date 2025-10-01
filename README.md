# Sistema de Envio de Mensagens

Um sistema web simples para gerenciamento de contatos e envio de mensagens em massa.

## Funcionalidades

### ✅ Cadastro de Contatos
- **ID único**: Gerado automaticamente
- **Nome**: Campo obrigatório
- **Telefone**: Campo obrigatório e único
- **Armazenamento**: LocalStorage (persistente no navegador)

### ✅ Editor de Mensagem
- **Template editável**: Campo de texto que pode ser modificado a qualquer momento
- **Persistência**: Mensagem salva automaticamente no LocalStorage
- **Validação**: Verificação antes do envio

### ✅ Sistema de Envio
- **Seleção múltipla**: Checkboxes para selecionar contatos
- **Disparo manual**: Botão "Disparar" para enviar mensagens
- **Confirmação**: Diálogo de confirmação antes do envio
- **Provider Mock**: Simulação de envio com logs no console e alertas

### ✅ Controle de Seleção
- **Selecionar Todos**: Botão para marcar todos os contatos
- **Desmarcar Todos**: Botão para desmarcar todos os contatos
- **Seleção individual**: Checkbox para cada contato

### ✅ Sistema de Logs
- **Histórico completo**: Registro de todos os envios
- **Status visual**: Indicadores de "Enviado" ou "Pendente"
- **Detalhes**: Timestamp, contato e resultado do envio
- **Limpeza**: Opção para limpar logs

### ✅ Reenvio
- **Reenvio inteligente**: Contatos já enviados podem ser reenviados
- **Template atualizado**: Usa a mensagem atual (editada)
- **Histórico preservado**: Mantém log de envios anteriores

## Como Usar

1. **Cadastrar Contatos**:
   - Preencha nome e telefone
   - Clique em "Cadastrar Contato"

2. **Editar Mensagem**:
   - Digite sua mensagem no campo "Template da Mensagem"
   - A mensagem é salva automaticamente

3. **Enviar Mensagens**:
   - Selecione os contatos desejados (checkboxes)
   - Clique em "Disparar Mensagem"
   - Confirme o envio

4. **Verificar Logs**:
   - Acompanhe o histórico na seção "Logs de Envio"
   - Veja o status de cada contato na lista

## Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Design responsivo e moderno
- **JavaScript ES6+**: Lógica da aplicação
- **LocalStorage**: Persistência de dados
- **Sem dependências externas**: Aplicação pura

## Características Técnicas

- **Sem autenticação**: Acesso direto
- **Sem Docker**: Aplicação web simples
- **Sem agendamento**: Envio manual apenas
- **Provider Mock**: Simulação gratuita de envio
- **Responsivo**: Funciona em desktop e mobile
- **Persistente**: Dados salvos no navegador

## Estrutura do Projeto

```
FreelaV2/
├── index.html      # Página principal
├── style.css       # Estilos da aplicação
├── script.js       # Lógica JavaScript
└── README.md       # Este arquivo
```

## Instalação e Execução

1. Clone ou baixe os arquivos
2. Abra `index.html` em qualquer navegador moderno
3. Comece a usar imediatamente!

## Funcionalidades do Provider Mock

O sistema inclui um provider de envio simulado que:
- Imprime detalhes no console do navegador
- Mostra alertas de confirmação no front-end
- Simula delays de rede realistas
- Registra logs de sucesso e erro
- **É completamente gratuito** (não cobra nada)

## Logs de Exemplo

```
📱 ENVIO SIMULADO:
   Para: João Silva (+55 11 99999-9999)
   Mensagem: Olá! Esta é uma mensagem de teste.
   Timestamp: 15/12/2024 14:30:25
   Status: ✅ Enviado com sucesso
---
```

## Suporte

Este é um sistema simples e funcional, perfeito para:
- Envio de mensagens promocionais
- Comunicação com clientes
- Testes de funcionalidade
- Prototipagem rápida

**Desenvolvido com foco na simplicidade e usabilidade!** 🚀
