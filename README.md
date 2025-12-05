# Sistema de Cadastro de Veículos

Uma aplicação React moderna para cadastro de veículos com validação em tempo real e integração com sistema norteador.

## 🎯 Funcionalidades

- **Validação em Tempo Real**: Cada campo é validado conforme o usuário digita utilizando `useState` e o evento `onChange`
- **Habilitação Condicional do Botão**: O botão "Salvar Cadastro" é habilitado apenas quando todos os campos estão válidos, utilizando `useEffect`
- **Requisição POST Simulada**: Formulário executa uma requisição POST para envio de dados do veículo
- **Design Minimalista Corporativo**: Interface limpa com hierarquia tipográfica clara e feedback visual imediato
- **Indicador de Progresso**: Barra visual mostrando o percentual de campos preenchidos

## 📋 Campos do Formulário

### Informações Básicas
- **Marca**: Texto obrigatório (mínimo 2 caracteres)
- **Modelo**: Texto obrigatório (mínimo 2 caracteres)
- **Ano**: Número obrigatório (entre 1900 e ano atual + 1)
- **Cor**: Seleção obrigatória (10 cores disponíveis)

### Dados Técnicos
- **Placa**: Formato brasileiro ABC-1234 ou ABCD-1234 (Mercosul)
- **Chassi (VIN)**: Exatamente 17 caracteres válidos
- **Combustível**: Seleção obrigatória (Gasolina, Diesel, Etanol, Híbrido, Elétrico, GNV)
- **Quilometragem**: Número válido (0 a 999.999 km)

## 🚀 Como Usar

### Instalação

```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/vehicle_registration_app.git
cd vehicle_registration_app

# Instalar dependências
pnpm install
```

### Desenvolvimento

```bash
# Iniciar servidor de desenvolvimento
pnpm dev
```

A aplicação estará disponível em `http://localhost:3000`

### Build para Produção

```bash
# Criar build otimizado
pnpm build

# Visualizar build
pnpm preview
```

## 🏗️ Estrutura do Projeto

```
vehicle_registration_app/
├── client/
│   ├── public/              # Arquivos estáticos
│   ├── src/
│   │   ├── components/      # Componentes reutilizáveis
│   │   │   ├── VehicleRegistrationForm.tsx  # Formulário principal
│   │   │   └── ...
│   │   ├── pages/           # Páginas da aplicação
│   │   │   └── Home.tsx
│   │   ├── App.tsx          # Componente raiz
│   │   ├── main.tsx         # Ponto de entrada
│   │   └── index.css        # Estilos globais
│   └── index.html
├── server/                  # Código do servidor (placeholder)
├── shared/                  # Código compartilhado
├── package.json
└── README.md
```

## 🎨 Design

O projeto utiliza o design **Minimalismo Corporativo Moderno** com:

- **Tipografia**: Playfair Display 700 para títulos, Inter 400-700 para corpo
- **Cores Primárias**: Azul corporativo (#0052CC) para ações
- **Cores de Validação**: Verde (#10B981) para sucesso, Vermelho (#EF4444) para erro
- **Espaçamento**: Generoso com padding e margins bem definidos
- **Componentes**: Baseados em shadcn/ui com Tailwind CSS 4

## 📝 Validações Implementadas

### Marca
- Campo obrigatório
- Mínimo 2 caracteres

### Modelo
- Campo obrigatório
- Mínimo 2 caracteres

### Ano
- Campo obrigatório
- Deve estar entre 1900 e ano atual + 1

### Placa
- Campo obrigatório
- Formato: ABC-1234 ou ABCD-1234 (Mercosul)
- Aceita com ou sem hífen

### Chassi (VIN)
- Campo obrigatório
- Exatamente 17 caracteres
- Caracteres válidos: A-H, J-N, P, R-Z, 0-9 (sem I, O, Q)

### Combustível
- Campo obrigatório
- Opções: Gasolina, Diesel, Etanol, Híbrido, Elétrico, GNV

### Quilometragem
- Campo obrigatório
- Número válido
- Máximo 999.999 km

## 🔄 Fluxo de Validação

1. **onChange**: Ao digitar, o campo é validado imediatamente
2. **Estado de Erro**: Mensagens de erro aparecem abaixo do campo
3. **Feedback Visual**: Ícone de checkmark aparece ao lado de campos válidos
4. **useEffect**: Monitora o estado geral e habilita/desabilita o botão
5. **Envio**: Requisição POST é executada quando o botão é clicado

## 🔌 Integração com Backend

Para integrar com um backend real, modifique o endpoint em `VehicleRegistrationForm.tsx`:

```typescript
const response = await fetch('/api/vehicles/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(formData),
});
```

Substitua `/api/vehicles/register` pela URL do seu endpoint real.

## 📦 Dependências Principais

- **React 19**: Framework UI
- **Vite**: Build tool
- **Tailwind CSS 4**: Utilitários CSS
- **shadcn/ui**: Componentes UI
- **Lucide React**: Ícones
- **TypeScript**: Tipagem estática

## 📄 Licença

MIT

## 👨‍💻 Autor

Desenvolvido como exemplo de aplicação React com validação em tempo real.

---

**Última atualização**: Dezembro 2025
