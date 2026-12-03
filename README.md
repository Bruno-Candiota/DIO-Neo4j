# DIO-Neo4j
Sistema de Recomendação Musical com Neo4j
Projeto introdutório de banco de dados em grafos para representar
usuários, músicas, artistas, gêneros musicais e hábitos de escuta. O
objetivo é consultar as conexões entre esses elementos e evoluir para
recomendações musicais.

Nível: iniciante
Tecnologia: Neo4j
Linguagem de consulta: Cypher

1. Contexto do problema
Em uma plataforma musical, usuários escutam faixas, acompanham artistas
e demonstram preferências por gêneros. O desafio é representar essas
informações e percorrer suas conexões para responder perguntas como:
quais músicas uma pessoa escutou, quem interpreta cada faixa, a qual
gênero ela pertence e que outras músicas podem ser sugeridas?

3. Por que utilizar grafos?
O Neo4j foi escolhido porque o problema é centrado nas relações entre
entidades. Nós representam usuários, músicas, artistas e gêneros;
relacionamentos representam as interações e associações; propriedades
armazenam informações como nome, identificador e quantidade de
reproduções. O modelo permite percorrer conexões diretamente, sem
depender de várias junções entre tabelas.

5. Modelo do grafo
O diagrama abaixo representa a modelagem visual inicial: Bruno escutou
"It's My Life", de Bon Jovi, associada ao Rock; Maria escutou "Love
Again", de Dua Lipa, associada ao Pop.


<img width="1533" height="712" alt="Untitled graph" src="https://github.com/user-attachments/assets/4e6c5883-80d0-4c42-874e-19c6ee6ec154" />


Estrutura lógica usada nos scripts
  Elemento           Rótulo / relacionamento   Propriedades
  Usuário            :Usuario                nome, id
Música             :Musica                 titulo
Artista            :Artista                  nome
Gênero             :Genero                 nome
Usuário → Música   :ESCUTOU                vezes
Música → Artista   :INTERPRETADA_POR       ---
Música → Gênero    :PERTENCE_A             ---

A imagem registra o esquema inicial. Nos scripts, os títulos e nomes são
propriedades de nós com rótulos genéricos. Isso evita criar um rótulo
diferente para cada música, artista ou gênero.
4. Estrutura do projeto
projeto_recomendacao_musical/
├── README.md
├── data/
│   ├── usuarios.csv
│   ├── musicas.csv
│   └── escutas.csv
├── docs/
│   └── modelo-grafo.webp
└── scripts/
    ├── 01_modelagem_e_carga.cypher
    ├── 02_consultas.cypher
    └── 03_carga_csv.cypher
    
5. Como executar
1. Crie uma instância no Neo4j Aura ou inicie um banco local no Neo4j
   Desktop.
2. Abra o Neo4j Browser e conecte-se ao banco.
3. Execute scripts/01_modelagem_e_carga.cypher.
4. Execute as consultas de scripts/02_consultas.cypher, uma por vez.
5. Para testar a importação CSV, siga a seção 8.
O script usa MERGE para evitar a duplicação dos nós ao ser executado
novamente. Se já houver dados criados com outra estrutura, confira o
banco antes de executar.
6. Script de modelagem e carga (Cypher)
A propriedade numérica vezes registra a quantidade de reproduções
informada no exemplo.
// Usuário Bruno e sua escuta
MERGE (bruno:Usuario {id: 3635})
SET bruno.nome = 'Bruno'
MERGE (musica1:Musica {titulo: "It's My Life"})
MERGE (artista1:Artista {nome: 'Bon Jovi'})
MERGE (genero1:Genero {nome: 'Rock'})
MERGE (bruno)-[r1:ESCUTOU]->(musica1)
SET r1.vezes = 3
MERGE (musica1)-[:INTERPRETADA_POR]->(artista1)
MERGE (musica1)-[:PERTENCE_A]->(genero1);

// Usuária Maria e sua escuta
MERGE (maria:Usuario {id: 3636})
SET maria.nome = 'Maria'
MERGE (musica2:Musica {titulo: 'Love Again'})
MERGE (artista2:Artista {nome: 'Dua Lipa'})
MERGE (genero2:Genero {nome: 'Pop'})
MERGE (maria)-[r2:ESCUTOU]->(musica2)
SET r2.vezes = 5
MERGE (musica2)-[:INTERPRETADA_POR]->(artista2)
MERGE (musica2)-[:PERTENCE_A]->(genero2);

7. Consultas de negócio
7.1 Quais músicas Bruno escutou?

MATCH (u:Usuario {nome: "Bruno"})
      -[r:ESCUTOU]->
      (m:Musica)
RETURN u.nome AS Usuario,
       m.titulo AS Musica,
       r.vezes AS Reproducoes;

       
7.2 Quais músicas tiveram mais reproduções?
MATCH (u:Usuario)-[e:ESCUTOU]->(m:Musica)
RETURN m.titulo AS musica, sum(e.vezes) AS total_reproducoes
ORDER BY total_reproducoes DESC;

7.3 Quais artistas estão associados a cada gênero?
MATCH (m:Musica)-[:E_DE]->(a:Artista)
      -[:PERTENCE_A]->(g:Genero)
RETURN m.titulo AS Musica,
       a.nome AS Artista,
       g.nome AS Genero;


7.4 Que outras músicas do mesmo gênero podem ser sugeridas a Bruno?
MATCH (u:Usuario {nome: 'Bruno'})-[:ESCUTOU]->(ouvida:Musica)
MATCH (ouvida)-[:PERTENCE_A]->(g:Genero)<-[:PERTENCE_A]-(sugestao:Musica)
WHERE NOT (u)-[:ESCUTOU]->(sugestao)
MATCH (sugestao)-[:INTERPRETADA_POR]->(a:Artista)
RETURN DISTINCT sugestao.titulo AS recomendacao,
       a.nome AS artista, g.nome AS genero;
       
Limitação da amostra: há apenas uma música por gênero. Portanto, a
consulta de recomendação pode retornar zero sugestões. Isso é esperado;
adicione mais músicas do mesmo gênero para testar essa regra.

7.5 Como visualizar o padrão completo?
MATCH (u:Usuario)-[e:ESCUTOU]->(m:Musica)
OPTIONAL MATCH (m)-[r1:INTERPRETADA_POR]->(a:Artista)
OPTIONAL MATCH (m)-[r2:PERTENCE_A]->(g:Genero)
RETURN u, e, m, r1, a, r2, g;
Para visualizar o esquema do banco:
CALL db.schema.visualization();

8. Dataset e carga por CSV
Os arquivos da pasta data/ contêm os dados em formato tabular. Para
usar LOAD CSV, os arquivos precisam estar acessíveis ao servidor
Neo4j. Em uma instalação local, normalmente são colocados na pasta
import. No Aura, utilize um método de importação acessível ao
ambiente; o caminho local do seu computador não é automaticamente
visível ao serviço.

Exemplo para ambiente local (ajuste o caminho conforme sua
configuração):
LOAD CSV WITH HEADERS FROM 'file:///usuarios.csv' AS row
MERGE (u:Usuario {id: toInteger(row.id)})
SET u.nome = row.nome;

LOAD CSV WITH HEADERS FROM 'file:///musicas.csv' AS row
MERGE (m:Musica {titulo: row.titulo})
MERGE (a:Artista {nome: row.artista})
MERGE (g:Genero {nome: row.genero})
MERGE (m)-[:INTERPRETADA_POR]->(a)
MERGE (m)-[:PERTENCE_A]->(g);

LOAD CSV WITH HEADERS FROM 'file:///escutas.csv' AS row
MATCH (u:Usuario {id: toInteger(row.usuario_id)})
MATCH (m:Musica {titulo: row.musica})
MERGE (u)-[e:ESCUTOU]->(m)
SET e.vezes = toInteger(row.vezes);

9. Evidências visuais
A imagem da seção 3 é a evidência visual inicial da modelagem. Depois de
executar as consultas no Neo4j Browser:
1. Execute a consulta 7.5 e selecione a visualização em grafo.
2. Salve uma captura de tela do resultado.
3. Execute as consultas 7.1 a 7.4 e registre os resultados.
4. Inclua as imagens nesta seção, por exemplo:
![Resultado da consulta de escutas](docs/resultado-escutas.png)
![Resultado da consulta de recomendação](docs/resultado-recomendacao.png)
As capturas de execução ainda precisam ser geradas no seu próprio Neo4j;
este README não apresenta resultados simulados.
10. Dificuldades e troubleshooting
    
A tabela reúne problemas comuns que podem surgir durante a execução.
Registre também os erros que ocorrerem efetivamente no seu ambiente, com
a mensagem e a solução aplicada.
  Dificuldade / mensagem              Causa provável          Como resolver
  Connection.MissingDatabaseError   A conexão não           Verifique se a instância
selecionou um banco     está ativa e selecione o
válido ou a instância   banco correto nos dados de
não está pronta.        conexão.

  Erro de sintaxe com nomes que têm   Identificadores         Prefira rótulos sem
espaços, acentos ou apóstrofos      especiais exigem        espaços/acentos, como
escaping e são mais     :Musica, e armazene o
difíceis de manter.     título na propriedade
titulo.

  CREATE duplica os dados ao        CREATE sempre cria    Use MERGE com
executar novamente                  novos nós e             propriedades
relacionamentos.        identificadoras, como id
e titulo.

  Consulta de recomendação retorna    Não existe outra música Cadastre mais músicas no
vazio                               conectada ao gênero     mesmo gênero e execute
escutado pelo usuário.  novamente.
LOAD CSV não encontra o arquivo   O arquivo não está em   Confira a pasta import,
um local acessível pelo o nome do arquivo e as
servidor Neo4j.         permissões/configurações
do ambiente.
Aprendizado da primeira versão
Na consulta inicial, a quantidade de reproduções foi representada por
uma propriedade com nome semelhante a `3x`. Para facilitar
filtros, somas e ordenações, o modelo utiliza uma propriedade numérica
chamada vezes, por exemplo ESCUTOU {vezes: 3}. Os títulos também
passam a ser propriedades de nós :Musica, em vez de rótulos
individuais.
11. Próximas melhorias
- Ampliar o dataset com mais usuários, músicas, artistas e gêneros.
- Adicionar relacionamentos :CURTIU e :SEGUE.
- Registrar a data das escutas para analisar hábitos ao longo do
  tempo.
- Criar recomendações com base em gêneros, artistas em comum e
  usuários com gostos semelhantes.
- Avaliar a qualidade das recomendações com métricas simples.
12. Conclusão
O projeto demonstra fundamentos de modelagem em grafos com Neo4j:
criação de nós, relacionamentos, propriedades e consultas Cypher. A
amostra é pequena e didática. Com mais dados e novas regras, o modelo
poderá evoluir para recomendações musicais mais relevantes.

