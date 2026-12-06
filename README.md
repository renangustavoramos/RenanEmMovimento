# RenanEmMovimento

## 1. Visão geral do projeto

O projeto consiste no desenvolvimento de uma plataforma web pessoal para centralizar, organizar e apresentar todas as informações relacionadas à minha jornada no esporte, desde o início na corrida de rua até a futura transição para o triatlo.

A plataforma deverá funcionar simultaneamente como um ambiente de gestão pessoal, permitindo o registro e acompanhamento detalhado de informações e métricas esportivas, e como um portal público, permitindo que outras pessoas acompanhem minha evolução, conheçam minha trajetória e entendam os desafios envolvidos nesse processo.

A proposta é documentar toda essa jornada de maneira estruturada, transparente e visual, permitindo acompanhar não apenas os resultados alcançados, mas também o processo de evolução.

## 2. Contexto e objetivos

Há alguns meses comecei a praticar corrida de rua e, desde então, venho evoluindo gradualmente, aumentando as distâncias percorridas, melhorando meu condicionamento e participando das minhas primeiras provas.

Meu objetivo é continuar evoluindo nas corridas, buscando melhores resultados e aumentando progressivamente as distâncias. Além disso, pretendo iniciar em breve os treinamentos de ciclismo e natação, dando início à minha preparação para o triatlo.

Um dos meus principais objetivos de longo prazo é participar de uma prova Ironman 70.3.

Paralelamente à evolução esportiva, pretendo começar a produzir conteúdos para o YouTube, em formato de vlog, compartilhando experiências, aprendizados, dificuldades, treinos, provas e todo o processo de transição da corrida para o triatlo.

Nesse contexto, a plataforma deverá atender a dois objetivos principais:

**1. Gestão e acompanhamento pessoal:** funcionar como uma fonte centralizada e estruturada de informações, permitindo registrar atividades, acompanhar indicadores, analisar a evolução esportiva e controlar os investimentos realizados ao longo da jornada.

**2. Transparência e compartilhamento:** disponibilizar essas informações publicamente, de maneira organizada e intuitiva, para que qualquer pessoa interessada possa acompanhar minha evolução, conhecer os resultados alcançados e entender como está sendo construída essa trajetória.

A plataforma também deverá transmitir uma mensagem de incentivo à prática esportiva, demonstrando que é possível começar gradualmente, estabelecer objetivos e evoluir com consistência.

## 3. Público-alvo

A plataforma terá dois públicos distintos:

- **Administrador:** responsável pelo cadastro, atualização, gerenciamento e controle de todas as informações.
- **Visitantes:** pessoas que desejam acompanhar minha jornada esportiva e consultar as informações disponibilizadas publicamente.

Não deverá ser necessário criar uma conta ou realizar login para consultar as informações públicas.

## 4. Estrutura geral da plataforma

A plataforma deverá ser dividida em duas áreas:

### 4.1. Área pública

Ambiente acessível a qualquer visitante, sem necessidade de autenticação.

Deverá apresentar as informações esportivas e os indicadores que forem definidos como públicos pelo administrador.

### 4.2. Área administrativa

Ambiente restrito, protegido por autenticação, destinado exclusivamente ao gerenciamento da plataforma.

O administrador deverá conseguir cadastrar, editar, excluir, consultar e publicar informações sem precisar realizar alterações diretamente na estrutura do site.

As informações cadastradas na área administrativa deverão alimentar automaticamente as páginas e os indicadores correspondentes da área pública, respeitando as configurações de visibilidade.

## 5. Requisitos funcionais

### RF01 — Dashboard e visão geral

A página inicial deverá apresentar uma visão consolidada da jornada esportiva.

Deverá conter:

- Resumo das modalidades praticadas.
- Total de treinos realizados.
- Distância total percorrida por modalidade.
- Horas acumuladas de treinamento.
- Indicadores de evolução.
- Recordes pessoais.
- Últimas provas realizadas.
- Próximas provas e desafios.
- Metas em andamento.
- Progresso em direção ao objetivo Ironman 70.3.

Deverá permitir a visualização de gráficos de evolução, com filtros por período (semanal, mensal e anual).

Os indicadores deverão ser atualizados automaticamente conforme novos registros forem realizados.

### RF02 — Gestão de treinamentos

Deverá existir uma área para registrar e consultar todos os treinamentos realizados.

A plataforma deverá suportar três modalidades:

- Corrida.
- Ciclismo.
- Natação.

Cada treinamento deverá permitir o registro das seguintes informações:

- Data e horário.
- Modalidade.
- Tipo de treinamento.
- Distância percorrida.
- Tempo total.
- Pace médio, quando aplicável.
- Velocidade média, quando aplicável.
- Frequência cardíaca média e máxima.
- Calorias estimadas.
- Elevação acumulada, quando aplicável.
- Cadência, quando aplicável.
- Potência, quando aplicável.
- Percepção de esforço.
- Equipamentos utilizados.
- Observações e comentários.
- Plano de treinamento relacionado.
- Prova ou objetivo relacionado.

Os campos deverão ser dinâmicos conforme a modalidade selecionada, evitando apresentar informações que não façam sentido para determinado esporte.

A área deverá disponibilizar:

- Listagem de treinamentos.
- Calendário de atividades.
- Filtros por modalidade, período e tipo de treinamento.
- Detalhamento individual de cada atividade.
- Gráficos de evolução e volume de treinamento.

### RF03 — Planos e ciclos de treinamento

Deverá existir uma área para cadastrar e acompanhar planos de treinamento.

Cada plano deverá permitir:

- Nome do plano.
- Modalidade.
- Objetivo.
- Data de início e término.
- Prova ou desafio relacionado.
- Estrutura semanal de treinamento.
- Descrição e observações.
- Status (planejado, em andamento, concluído ou cancelado).

Deverá ser possível relacionar os treinamentos realizados a um plano específico, permitindo analisar a execução do planejamento e a evolução ao longo do ciclo.

### RF04 — Gestão de provas e competições

Deverá existir uma área para registrar todas as provas das quais participei ou pretendo participar.

Cada prova deverá permitir:

- Nome.
- Modalidade.
- Data.
- Localização.
- Distância.
- Status (planejada, realizada ou cancelada).
- Tempo oficial.
- Pace ou velocidade média.
- Posição geral.
- Posição na categoria.
- Faixa etária.
- Valor da inscrição.
- Fotos e registros.
- Comentários sobre a experiência.
- Plano de treinamento relacionado.

Cada prova deverá possuir uma página de detalhamento, apresentando seus resultados, informações gerais e os treinamentos relacionados à preparação.

### RF05 — Gestão de equipamentos

Deverá existir uma área para cadastrar e acompanhar todos os equipamentos utilizados na jornada esportiva.

Cada equipamento deverá permitir:

- Nome.
- Categoria.
- Marca.
- Modelo.
- Foto.
- Data de aquisição.
- Valor pago.
- Status (em uso, aposentado ou vendido).
- Observações.
- Quilometragem acumulada, quando aplicável.
- Horas de utilização, quando aplicável.

Deverá ser possível relacionar equipamentos aos treinamentos e provas realizados, permitindo acompanhar seu histórico de utilização.

A plataforma deverá apresentar informações consolidadas sobre a utilização dos equipamentos, incluindo quilometragem acumulada e histórico de uso.

### RF06 — Controle financeiro e investimentos

Deverá existir uma área para registrar todos os investimentos realizados na jornada esportiva.

As despesas deverão ser classificadas por categorias, como:

- Equipamentos.
- Inscrições em provas.
- Assessoria esportiva.
- Academia.
- Suplementação e nutrição.
- Vestuário.
- Viagens e hospedagens.
- Outros.

Cada lançamento deverá permitir:

- Descrição.
- Categoria.
- Valor.
- Data.
- Modalidade relacionada, quando aplicável.
- Equipamento ou prova relacionada, quando aplicável.
- Forma de pagamento, opcionalmente.
- Observações.

A plataforma deverá apresentar indicadores financeiros, incluindo:

- Investimento total acumulado.
- Investimento por modalidade.
- Investimento por categoria.
- Evolução mensal e anual.
- Custo médio por quilômetro percorrido.
- Investimento relacionado a cada prova.

O administrador deverá conseguir definir quais informações financeiras poderão ser visualizadas publicamente.

### RF07 — Metas e conquistas

Deverá existir uma área para registrar objetivos esportivos e acompanhar seu progresso.

Cada meta deverá permitir:

- Nome.
- Descrição.
- Modalidade.
- Data desejada para conclusão.
- Indicador de progresso.
- Status.
- Resultado alcançado.
- Registro fotográfico ou observações.

Deverá ser possível apresentar metas futuras e conquistas já realizadas, criando uma linha do tempo da evolução esportiva.

### RF08 — Integração entre informações

As diferentes áreas da plataforma deverão estar interligadas.

Exemplos:

- Ao acessar uma prova, deverá ser possível consultar o plano de treinamento relacionado.
- Ao acessar um equipamento, deverá ser possível visualizar os treinamentos e provas em que foi utilizado.
- Ao acessar um plano de treinamento, deverá ser possível consultar todos os treinos vinculados.
- Ao acessar um treinamento, deverá ser possível consultar os equipamentos utilizados.
- Ao acessar uma prova, deverá ser possível visualizar os investimentos relacionados a ela.

As relações deverão ser construídas por meio de registros vinculados, evitando duplicidade de informações.

### RF09 — Configuração de visibilidade

O administrador deverá conseguir definir quais informações serão públicas e quais serão restritas.

A configuração deverá contemplar, sempre que aplicável:

- Visibilidade de treinos.
- Visibilidade de provas.
- Visibilidade de equipamentos.
- Visibilidade de investimentos.
- Visibilidade de metas.
- Visibilidade de indicadores pessoais.

Informações privadas não poderão ser disponibilizadas por meio de páginas públicas, consultas ou endpoints acessíveis sem autenticação.

### RF10 — Administração e gerenciamento

A área administrativa deverá disponibilizar uma interface simples para gerenciar todas as informações.

Deverá permitir:

- Criar registros.
- Editar registros.
- Excluir registros.
- Consultar registros.
- Pesquisar e filtrar informações.
- Gerenciar imagens e arquivos.
- Controlar a publicação de informações.
- Visualizar indicadores consolidados.

O administrador deverá conseguir gerenciar a plataforma sem conhecimentos técnicos ou necessidade de acessar o banco de dados diretamente.

## 6. Requisitos não funcionais

### RNF01 — Usabilidade

A interface deverá ser intuitiva, simples e de fácil navegação, permitindo que pessoas com diferentes níveis de familiaridade com tecnologia consigam consultar as informações.

### RNF02 — Responsividade

A plataforma deverá ser totalmente responsiva, funcionando adequadamente em:

- Computadores.
- Notebooks.
- Tablets.
- Smartphones.

### RNF03 — Identidade visual

O design deverá transmitir uma identidade esportiva, moderna e profissional.

Não existe uma identidade visual previamente definida. Portanto, há liberdade para propor uma combinação de cores, tipografia, ícones e componentes que represente bem a proposta.

A experiência deverá priorizar clareza, boa hierarquia visual e facilidade de leitura dos indicadores.

### RNF04 — Performance

As páginas deverão apresentar carregamento rápido, mesmo com o crescimento do volume de registros, gráficos e imagens.

### RNF05 — Segurança

A área administrativa deverá possuir autenticação e controle de acesso.

Informações privadas deverão ser protegidas, especialmente dados financeiros e registros pessoais.

### RNF06 — Integridade dos dados

As informações deverão ser armazenadas de maneira estruturada, com relacionamentos consistentes entre treinos, provas, equipamentos, planos e investimentos.

Alterações e exclusões deverão preservar a integridade dos registros relacionados.

### RNF07 — Escalabilidade

A estrutura deverá permitir a inclusão de novas modalidades, métricas, funcionalidades e integrações sem necessidade de reconstrução completa da plataforma.

## 7. Navegação e organização visual

A plataforma deverá possuir uma navegação principal lateral no desktop, organizando as informações em áreas específicas.

Sugestão inicial de menus:

**Área pública:**
- Início.
- Minha jornada.
- Treinamentos.
- Provas.
- Equipamentos.
- Investimentos.
- Metas e conquistas.

**Área administrativa:**
- Dashboard.
- Treinamentos.
- Planos de treinamento.
- Provas.
- Equipamentos.
- Investimentos.
- Metas e conquistas.
- Configurações.

Em dispositivos móveis, a navegação deverá ser adaptada para um menu compacto, garantindo uma experiência confortável e intuitiva.

## 8. Evoluções futuras

A arquitetura deverá considerar a possibilidade de implementar futuramente:

- Integração com Garmin Connect.
- Integração com Strava.
- Importação automática de atividades.
- Importação de arquivos GPX e FIT.
- Integração com plataformas de treinamento.
- Publicação de vídeos do YouTube.
- Galeria de fotos e vídeos.
- Linha do tempo da jornada.
- Comparativos de desempenho entre períodos.
- Relatórios avançados de evolução.
- Exportação de dados em CSV ou Excel.

Essas funcionalidades não precisam estar disponíveis na primeira versão, mas a estrutura deverá evitar decisões que dificultem sua implementação posterior.

## 9. Diretrizes gerais do projeto

A plataforma deverá ser desenvolvida com foco na simplicidade, organização e qualidade da experiência.

Mais do que apresentar números isolados, deverá contar uma história: a evolução de uma pessoa que começou na corrida, passou a explorar novas modalidades e estabeleceu como objetivo completar uma prova Ironman 70.3.

A navegação entre as informações deverá ser natural, permitindo que o visitante explore os dados e compreenda como cada etapa da jornada se conecta às demais.

A área administrativa deverá ser prática e eficiente, permitindo que o registro das informações faça parte da rotina, sem se tornar uma atividade complexa ou demorada.
