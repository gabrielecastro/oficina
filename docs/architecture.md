# Arquitetura do Projeto

Este documento define os padrões de arquitetura, organização de arquivos, responsabilidades e convenções utilizadas no desenvolvimento do Sistema de Gestão para Oficina Mecânica.

O objetivo é manter o código organizado, previsível, reutilizável e de fácil manutenção, sem criar complexidade desnecessária.

# 1. Arquitetura geral

O projeto utiliza a arquitetura de **monólito modular**, organizado em um monorepositório.

Frontend e backend ficam dentro do mesmo repositório, mas possuem estruturas e responsabilidades independentes.

```text
oficina/
├── frontend/
├── backend/
├── docs/
├── .gitignore
└── README.md
```

### Responsabilidades

| Camada | Responsabilidade |
|---|---|
| Frontend | Interface e interação com o usuário |
| Backend | API, regras de negócio e processamento |
| Banco de dados | Persistência das informações |
| Docs | Documentação técnica |

A comunicação entre frontend e backend acontece por meio de uma API REST, utilizando HTTP e JSON.

O frontend nunca acessa diretamente o banco de dados.

# 2. Frontend

## 2.1. Tecnologias

- React
- TypeScript
- Vite
- Material UI (MUI)
- React Router
- Context API
- TanStack Query
- Axios
- React Hook Form
- Zod

## 2.2. Organização de pastas

Utilizaremos uma organização por tipo de arquivo (*Type-based Architecture*), agrupando as páginas por domínio.

Estrutura inicial:

```text
frontend/
├── src/
│   ├── components/
│   │   ├── common/
│   │   └── layout/
│   │
│   ├── pages/
│   │   ├── Dashboard/
│   │   ├── Clients/
│   │   ├── Vehicles/
│   │   ├── WorkOrders/
│   │   ├── Parts/
│   │   └── Financial/
│   │
│   ├── services/
│   ├── hooks/
│   ├── contexts/
│   ├── routes/
│   ├── providers/
│   ├── types/
│   ├── constants/
│   ├── utils/
│   ├── styles/
│   │
│   ├── App.tsx
│   └── main.tsx
│
├── public/
├── .env
├── .env.example
├── package.json
├── package-lock.json
├── tsconfig.json
└── vite.config.ts
```

As pastas e arquivos serão criados conforme a necessidade.

## 2.3. Componentes

Os componentes serão divididos em duas categorias principais.

**`components/common/`**

Componentes genéricos, reutilizáveis em diferentes partes do sistema.

Exemplos:
- Botões personalizados.
- Campos de formulário.
- Modais.
- Tabelas genéricas.
- Componentes de feedback.

**`components/layout/`**

Componentes responsáveis pela estrutura visual compartilhada da aplicação.

Exemplos:
- Sidebar.
- Header.
- Layout principal.
- Navegação.

### Componentes específicos de páginas

Quando um componente pertence exclusivamente a uma página ou domínio, ficará dentro da própria pasta da página.

Exemplo:

```text
pages/
└── WorkOrders/
    ├── components/
    │   ├── WorkOrderForm.tsx
    │   ├── WorkOrderStatus.tsx
    │   └── WorkOrderSummary.tsx
    │
    ├── WorkOrdersPage.tsx
    └── WorkOrderDetailsPage.tsx
```

Se futuramente um componente passar a ser utilizado em diferentes domínios, podemos promovê-lo para `components/common/`.

## 2.4. Services

A pasta `services/` será responsável pelas chamadas HTTP à API.

Cada domínio terá seu próprio arquivo de serviços.

Exemplo:

```text
services/
├── api.ts
├── clients.service.ts
├── vehicles.service.ts
└── workOrders.service.ts
```

O arquivo `api.ts` centraliza a configuração do Axios.

Exemplo:

```typescript
// services/api.ts

import axios from 'axios';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});
```

Exemplo de serviço:

```typescript
// services/clients.service.ts

import { api } from './api';

export async function getClients() {
  const response = await api.get('/clients/');
  return response.data;
}

export async function createClient(data: CreateClientData) {
  const response = await api.post('/clients/', data);
  return response.data;
}
```

Os services não devem conter regras de negócio da interface nem controlar estados de componentes.

Sua responsabilidade é realizar a comunicação HTTP e retornar os dados.

## 2.5. Hooks

A pasta `hooks/` será responsável pelos hooks reutilizáveis da aplicação e pelas operações de dados utilizando TanStack Query.

Os hooks serão organizados por domínio.

Exemplo:

```text
hooks/
├── clients/
│   ├── useClients.ts
│   └── useCreateClient.ts
│
└── workOrders/
    ├── useWorkOrders.ts
    └── useCreateWorkOrder.ts
```

Exemplo de consulta:

```typescript
// hooks/clients/useClients.ts

import { useQuery } from '@tanstack/react-query';
import { getClients } from '@/services/clients.service';

export function useClients() {
  return useQuery({
    queryKey: ['clients'],
    queryFn: getClients,
  });
}
```

Exemplo de utilização:

```tsx
function ClientsPage() {
  const { data, isLoading, isError } = useClients();

  if (isLoading) return <p>Carregando...</p>;

  if (isError) return <p>Erro ao carregar clientes.</p>;

  return <ClientsTable clients={data} />;
}
```

Os hooks também poderão conter operações de criação, edição e exclusão, utilizando mutations do TanStack Query.

## 2.6. Gerenciamento de estado

Cada ferramenta terá uma responsabilidade específica.

| Ferramenta | Responsabilidade |
|---|---|
| Context API | Estados globais da interface |
| TanStack Query | Dados recebidos da API |
| React Hook Form | Estado dos formulários |
| useState | Estados locais dos componentes |

### Context API

Utilizaremos Context API somente quando um estado precisar ser compartilhado entre diferentes partes da interface.

Exemplos:
- Estado da sidebar.
- Preferências visuais.
- Informações globais da interface.

Não utilizaremos Context API para armazenar clientes, veículos, ordens de serviço ou outros dados vindos da API.

### TanStack Query

Será responsável por:
- Consultas à API.
- Cache de dados.
- Estados de carregamento e erro.
- Mutations.
- Atualização e invalidação de consultas.

### React Hook Form

Será responsável pelo gerenciamento dos formulários, incluindo valores, erros e submissões.

## 2.7. Formulários e validações

Utilizaremos:

- React Hook Form para gerenciamento dos formulários.
- Zod para definição dos schemas e validações.
- `@hookform/resolvers` para integração entre as ferramentas.

Exemplo:

```typescript
import { z } from 'zod';

export const clientSchema = z.object({
  name: z.string().min(1, 'Nome obrigatório'),
  phone: z.string().min(1, 'Telefone obrigatório'),
  email: z.string().email('E-mail inválido').optional().or(z.literal('')),
});
```

O schema será utilizado na configuração do formulário.

```tsx
const form = useForm({
  resolver: zodResolver(clientSchema),
  defaultValues: {
    name: '',
    phone: '',
    email: '',
  },
});
```

As validações do frontend melhoram a experiência do usuário, mas não substituem as validações do backend.

## 2.8. Rotas

As rotas serão organizadas por domínio dentro de `routes/`.

Exemplo:

```text
routes/
├── index.tsx
├── clients.routes.tsx
├── vehicles.routes.tsx
└── workOrders.routes.tsx
```

Cada arquivo será responsável pelas rotas de seu domínio.

O arquivo `index.tsx` centralizará a composição das rotas.

## 2.9. Types

Os tipos compartilhados serão organizados por domínio em `types/`.

Exemplo:

```text
types/
├── client.types.ts
├── vehicle.types.ts
├── workOrder.types.ts
└── payment.types.ts
```

Exemplo de tipo:

```typescript
export interface Client {
  id: number;
  name: string;
  phone: string;
  email?: string;
}
```

Tipos utilizados exclusivamente por um componente poderão permanecer no próprio arquivo ou em um arquivo próximo a ele.

## 2.10. Providers

A pasta `providers/` centralizará os providers globais da aplicação.

Exemplo:

```text
providers/
├── AppProviders.tsx
├── QueryProvider.tsx
└── ThemeProvider.tsx
```

O `AppProviders` será responsável por reunir os providers necessários.

Isso evita concentrar todas as configurações diretamente no `main.tsx`.

## 2.11. Styles

Os estilos globais e configurações do tema ficarão em `styles/`.

Exemplo:

```text
styles/
├── theme.ts
└── global.css
```

Utilizaremos o tema do MUI para centralizar cores, tipografia e configurações visuais.

Para estilos específicos, priorizaremos `sx`, `styled` ou arquivos locais quando necessário.

## 2.12. Constants e Utils

**`constants/`**

Valores fixos e configurações compartilhadas.

Exemplos:
- Opções de status.
- Configurações de paginação.
- Listas de opções utilizadas em formulários.

**`utils/`**

Funções auxiliares reutilizáveis.

Exemplos:
- Formatação de moeda.
- Formatação de datas.
- Máscaras e normalizações.
- Funções de conversão.

Regras de negócio não devem ser escondidas em funções utilitárias genéricas.

## 2.13. Aliases de importação

Utilizaremos o alias `@/` para representar a pasta `src/`.

Exemplo:

```typescript
import { Button } from '@/components/common/Button';
import { api } from '@/services/api';
import { useClients } from '@/hooks/clients/useClients';
```

O alias será configurado no TypeScript e no Vite.

Isso evita caminhos relativos extensos, como:

```typescript
import { api } from '../../../services/api';
```

## 2.14. Nomenclatura de arquivos

| Elemento | Padrão | Exemplo |
|---|---|---|
| Componentes | PascalCase | `ClientForm.tsx` |
| Páginas | PascalCase | `ClientsPage.tsx` |
| Hooks | camelCase com `use` | `useClients.ts` |
| Services | camelCase | `clients.service.ts` |
| Types | camelCase + `.types` | `client.types.ts` |
| Testes | nome original + `.test` | `ClientForm.test.tsx` |
| Constants | camelCase | `workOrderStatus.ts` |
| Utils | camelCase | `formatCurrency.ts` |
| Pastas de domínio | kebab-case | `work-orders/` |

Pastas específicas de páginas e componentes seguirão PascalCase quando representarem o nome de uma página ou componente.

## 2.15. Exportações

Preferiremos named exports em vez de default exports.

Cada componente poderá possuir seu próprio `index.ts` para facilitar a importação.

Exemplo:

```text
components/
└── Button/
    ├── Button.tsx
    └── index.ts
```

No arquivo `Button.tsx`:

```tsx
export function Button() {
  return <button>Salvar</button>;
}
```

No arquivo `index.ts`:

```typescript
export { Button } from './Button';
```

Importação:

```typescript
import { Button } from '@/components/common/Button';
```

Não utilizaremos um arquivo central de exportações para toda a aplicação. Os arquivos `index.ts` serão locais a cada componente ou módulo quando fizerem sentido.

## 2.16. Testes

Utilizaremos:
- Vitest.
- React Testing Library.

Os testes ficarão próximos aos arquivos que estão testando.

Exemplo:

```text
components/
└── ClientForm/
    ├── ClientForm.tsx
    └── ClientForm.test.tsx
```

# 3. Backend

## 3.1. Tecnologias

- Python
- Django
- Django REST Framework
- PostgreSQL
- Django ORM
- drf-spectacular

## 3.2. Organização de pastas

O backend será organizado por módulos de domínio utilizando Django Apps.

Estrutura de referência:

```text
backend/
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
│
├── apps/
│   ├── core/
│   ├── clients/
│   ├── vehicles/
│   ├── work_orders/
│   ├── parts/
│   ├── payments/
│   └── financial/
│
├── manage.py
├── requirements.txt
├── .env
└── .env.example
```

Cada app será responsável pelo seu próprio domínio.

A organização interna de cada app será criada conforme a necessidade, sem antecipar pastas vazias.

## 3.3. Responsabilidade dos módulos

| Módulo | Responsabilidade |
|---|---|
| core | Recursos realmente compartilhados |
| clients | Cadastro e gerenciamento de clientes |
| vehicles | Cadastro e histórico de veículos |
| work_orders | Ordens de serviço, itens e orçamentos |
| parts | Cadastro e informações de peças |
| payments | Pagamentos e comprovantes |
| financial | Consultas e indicadores financeiros |

O módulo `core` não deve se transformar em um local para armazenar qualquer código sem domínio definido.

## 3.4. Organização interna dos módulos

Quando a complexidade justificar, os módulos poderão seguir uma estrutura como:

```text
apps/
└── clients/
    ├── models/
    ├── serializers/
    ├── views/
    ├── services/
    ├── tests/
    ├── urls.py
    └── apps.py
```

Não precisamos criar todas essas pastas desde o início.

Um módulo simples pode começar com a estrutura padrão do Django e ser organizado conforme crescer.

## 3.5. Responsabilidade de cada camada

### Models

Representam as entidades e seus relacionamentos no banco de dados.

Também definem restrições estruturais e comportamentos diretamente ligados à entidade.

Exemplo:

```python
class Client(models.Model):
    name = models.CharField(max_length=150)
    phone = models.CharField(max_length=20)
    email = models.EmailField(blank=True)

    is_active = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

### Serializers

Responsáveis pela conversão entre objetos Python e JSON, além da validação estrutural dos dados recebidos pela API.

Exemplo:

```python
class ClientSerializer(serializers.ModelSerializer):
    class Meta:
        model = Client
        fields = [
            'id',
            'name',
            'phone',
            'email',
        ]
```

### Views

Responsáveis por receber as requisições HTTP, coordenar o fluxo da operação e devolver as respostas da API.

Exemplo:

```python
class ClientViewSet(ModelViewSet):
    queryset = Client.objects.filter(is_active=True)
    serializer_class = ClientSerializer
```

### Services

Responsáveis pelas operações e regras de negócio que precisam de uma camada própria.

Não criaremos um service para toda operação simples. Utilizaremos essa camada quando houver lógica de negócio relevante, coordenação entre módulos ou operações mais complexas.

Exemplo simplificado:

```python
def create_client(data):
    return Client.objects.create(**data)
```

Em operações mais complexas, o service poderá coordenar diferentes entidades e garantir a consistência da operação.

## 3.6. Comunicação entre módulos

Cada módulo é responsável pelas próprias regras de negócio.

Um módulo pode acessar modelos de outro domínio para realizar consultas e estabelecer relacionamentos.

Entretanto, quando precisar executar uma operação que pertence às regras de negócio de outro módulo, deverá utilizar a camada de services correspondente.

Exemplo:

O módulo `work_orders` pode consultar informações de um cliente e associá-lo à ordem de serviço.

Mas não deve implementar diretamente uma operação que pertence exclusivamente às regras do módulo `payments`.

Essa separação reduz o acoplamento e evita duplicação de regras.

## 3.7. Regras de negócio e validações

As responsabilidades serão divididas entre as camadas:

| Camada | Responsabilidade |
|---|---|
| Model | Estrutura, relacionamentos e integridade dos dados |
| Serializer | Validação dos dados recebidos pela API |
| Service | Regras de negócio e operações complexas |
| View | Coordenação da requisição e resposta HTTP |

Exemplo:

Ao registrar um pagamento, o serializer pode validar se os campos obrigatórios foram enviados.

O service verifica se o valor total dos métodos de pagamento corresponde ao valor devido e se a ordem pode ser quitada.

A operação atualiza os registros envolvidos de forma consistente.

## 3.8. Transações

Utilizaremos `transaction.atomic()` quando uma operação envolver múltiplas alterações que precisam acontecer em conjunto.

Exemplo:

```python
from django.db import transaction

@transaction.atomic
def register_payment(work_order, payment_data):
    payment = Payment.objects.create(
        work_order=work_order,
        **payment_data
    )

    work_order.status = 'paid'
    work_order.save(update_fields=['status'])

    return payment
```

Se uma etapa falhar, as alterações da transação serão revertidas.

Esse cuidado é especialmente importante nas operações financeiras.

## 3.9. URLs e API

Cada módulo terá seu próprio arquivo `urls.py`.

O arquivo central `config/urls.py` será responsável por reunir as rotas.

A API utilizará o prefixo:

```text
/api/v1/
```

Exemplos:

```text
/api/v1/clients/
/api/v1/vehicles/
/api/v1/work-orders/
/api/v1/payments/
```

A separação por versão facilita futuras evoluções da API.

## 3.10. Respostas e erros da API

Utilizaremos inicialmente o padrão de respostas e erros do Django REST Framework.

Não criaremos um formato personalizado de resposta para toda a aplicação sem necessidade.

Os códigos HTTP serão utilizados de acordo com o resultado da operação.

Exemplos:

| Código | Significado |
|---|---|
| 200 | Requisição concluída |
| 201 | Registro criado |
| 204 | Operação concluída sem conteúdo de resposta |
| 400 | Dados inválidos |
| 404 | Registro não encontrado |
| 500 | Erro interno do servidor |

As mensagens de validação devem ser claras e úteis para o frontend.

## 3.11. Banco de dados e identificadores

Utilizaremos PostgreSQL com Django ORM.

O banco será acessado exclusivamente pelo backend.

Utilizaremos inicialmente `BigAutoField` como tipo padrão de chave primária.

Quando necessário, entidades poderão possuir códigos próprios de identificação para uso operacional.

Exemplo de código de ordem de serviço:

```text
OS-2026-0001
```

O código operacional será diferente da chave primária interna do banco.

## 3.12. Exclusão de registros

Utilizaremos exclusão lógica (`soft delete`) somente quando fizer sentido para preservar informações históricas.

Exemplo:

```python
is_active = models.BooleanField(default=True)
```

Nesse caso, o registro pode ser desativado sem ser removido fisicamente.

Não aplicaremos exclusão lógica indiscriminadamente a todas as entidades.

Informações financeiras e registros históricos deverão preservar sua integridade.

## 3.13. Datas e horários

Utilizaremos:

```python
USE_TZ = True
TIME_ZONE = 'America/Sao_Paulo'
```

Datas operacionais serão registradas conforme a necessidade do negócio.

Campos técnicos de criação e atualização utilizarão:

```python
created_at = models.DateTimeField(auto_now_add=True)
updated_at = models.DateTimeField(auto_now=True)
```

É importante distinguir datas de eventos operacionais de datas técnicas de registro.

## 3.14. Arquivos e anexos

O armazenamento será realizado por meio da abstração Django Storage.

- Desenvolvimento: armazenamento local.
- Produção: Object Storage.

O banco de dados armazenará os metadados e referências dos arquivos, não o conteúdo binário diretamente.

Os arquivos serão privados por padrão.

No MVP, serão aceitos inicialmente arquivos de imagem e PDF.

## 3.15. Autenticação

O MVP será utilizado localmente, inicialmente sem login.

Entretanto, autenticação e controle de acesso serão obrigatórios antes da disponibilização em produção.

A implementação futura deverá permitir identificar os usuários responsáveis pelas operações, sem acoplar antecipadamente as regras de negócio a uma solução específica de autenticação.

## 3.16. Configurações

As configurações do Django serão separadas por ambiente:

```text
config/
└── settings/
    ├── base.py
    ├── development.py
    └── production.py
```

O arquivo `base.py` conterá as configurações compartilhadas.

Os demais arquivos complementarão ou sobrescreverão configurações específicas de cada ambiente.

As variáveis de ambiente serão carregadas a partir do `.env`, utilizando `python-dotenv` e `os.environ` ou `os.getenv`.

## 3.17. Documentação da API

Utilizaremos `drf-spectacular` para gerar a documentação OpenAPI.

Disponibilizaremos interfaces Swagger UI e Redoc para consultar os endpoints, parâmetros, dados esperados e respostas.

## 3.18. Tarefas assíncronas

Não utilizaremos Celery ou Redis inicialmente.

Tarefas assíncronas poderão ser avaliadas futuramente, caso surjam necessidades reais.

## 3.19. Testes

Os testes do backend utilizarão:

- Django Test Framework.
- DRF APIClient.

Os testes serão organizados por módulo, próximos às funcionalidades correspondentes.

As regras financeiras, aprovações, pagamentos, mudanças de status e liberação de veículos deverão receber atenção especial.

# 4. Fluxo geral de dados

O fluxo de uma operação no sistema seguirá esta organização:

```text
Usuário
   ↓
Página React
   ↓
React Hook Form / Zod
   ↓
Hook TanStack Query
   ↓
Service Axios
   ↓
API Django REST Framework
   ↓
Serializer
   ↓
View
   ↓
Service de negócio (quando necessário)
   ↓
Model / Django ORM
   ↓
PostgreSQL
```

Exemplo: cadastro de um cliente.

1. O usuário preenche o formulário.
2. O React Hook Form gerencia os campos.
3. O Zod valida os dados no frontend.
4. O hook de criação chama o service.
5. O Axios envia os dados para a API.
6. O serializer valida a entrada.
7. A view coordena a operação.
8. O backend cria o cliente.
9. A API retorna os dados.
10. O TanStack Query atualiza o cache.

# 5. Princípios de desenvolvimento

Durante o desenvolvimento, seguiremos os seguintes princípios:

- Responsabilidade única: cada módulo e componente deve ter uma responsabilidade clara.
- Reutilização consciente: evitar duplicação sem criar abstrações prematuras.
- Baixo acoplamento: os módulos devem depender o mínimo possível uns dos outros.
- Separação de responsabilidades: interface, comunicação, dados e regras de negócio devem permanecer organizados.
- Simplicidade: escolher soluções simples antes de introduzir complexidade.
- Consistência: manter padrões de nomenclatura, organização e implementação.
- Testabilidade: desenvolver de maneira que as regras importantes possam ser testadas.
- Evolução gradual: a arquitetura pode crescer conforme as necessidades reais do sistema.

---

**Documento:** Arquitetura do Projeto  
**Projeto:** Sistema de Gestão para Oficina Mecânica  
**Arquitetura:** Monólito modular  
**Frontend:** React + TypeScript  
**Backend:** Python + Django REST Framework  
**Banco de dados:** PostgreSQL
