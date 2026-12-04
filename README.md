# DIO-Neo4j
# Sistema de Recomendação Musical com Neo4j

Projeto introdutório de banco de dados em grafos para representar usuários, músicas, artistas, gêneros musicais e hábitos de escuta.

O objetivo é consultar as conexões entre esses elementos e evoluir para recomendações musicais.

**Nível:** Iniciante  
**Tecnologia:** Neo4j  
**Linguagem de consulta:** Cypher

---

## 1. Contexto do problema

Em uma plataforma musical, usuários escutam faixas, acompanham artistas e demonstram preferências por gêneros.

O desafio é representar essas informações e percorrer suas conexões para responder perguntas como:

- Quais músicas uma pessoa escutou?
- Quem interpreta cada faixa?
- A qual gênero musical ela pertence?
- Que outras músicas podem ser sugeridas?

## 2. Por que utilizar grafos?

O Neo4j foi escolhido porque o problema é centrado nas relações entre entidades.

- **Nós:** representam usuários, músicas, artistas e gêneros.
- **Relacionamentos:** representam as interações e associações.
- **Propriedades:** armazenam informações como nome, identificador e quantidade de reproduções.

O modelo permite percorrer conexões diretamente, sem depender de várias junções entre tabelas.

## 3. Modelo do grafo

O diagrama abaixo representa a modelagem visual inicial: Bruno escutou "It's My Life", de Bon Jovi, associada ao Rock; Maria escutou "Love Again", de Dua Lipa, associada ao Pop.

![Modelo inicial do grafo](https://github.com/user-attachments/assets/4e6c5883-80d0-4c42-874e-19c6ee6ec154)

### Estrutura lógica usada nos scripts

| Elemento | Rótulo / Relacionamento | Propriedades |
|---|---|---|
| Usuário | `:Usuario` | `nome`, `id` |
| Música | `:Musica` | `titulo` |
| Artista | `:Artista` | `nome` |
| Gênero | `:Genero` | `nome` |
| Usuário → Música | `:ESCUTOU` | `vezes` |
| Música → Artista | `:INTERPRETADA_POR` | — |
| Música → Gênero | `:PERTENCE_A` | — |

A imagem registra o esquema inicial. Nos scripts, os títulos e nomes são propriedades de nós com rótulos genéricos. Isso evita criar um rótulo diferente para cada música, artista ou gênero.

## 4. Estrutura do projeto

```text
projeto_recomendacao_musical/
│
├── README.md
│
├── data/
│   ├── usuarios.csv
│   ├── musicas.csv
│   └── escutas.csv
│
├── docs/
│   └── modelo-grafo.webp
│
└── scripts/
    ├── 01_modelagem_e_carga.cypher
    ├── 02_consultas.cypher
    └── 03_carga_csv.cypher
```

## 5. Como executar

1. Crie uma instância no Neo4j Aura ou inicie um banco local no Neo4j Desktop.
2. Abra o Neo4j Browser e conecte-se ao banco.
3. Execute `scripts/01_modelagem_e_carga.cypher`.
4. Execute as consultas de `scripts/02_consultas.cypher`, uma por vez.
5. Para testar a importação CSV, siga a seção 8.

**Observação:** O script usa `MERGE` para evitar a duplicação dos nós ao ser executado novamente. Se já houver dados criados com outra estrutura, confira o banco antes de executar.

## 6. Script de modelagem e carga (Cypher)

A propriedade numérica `vezes` registra a quantidade de reproduções informada no exemplo.

### Usuário Bruno e sua escuta

```cypher
MERGE (bruno:Usuario {id: 3635})
SET bruno.nome = 'Bruno'

MERGE (musica1:Musica {titulo: "It's My Life"})
MERGE (artista1:Artista {nome: 'Bon Jovi'})
MERGE (genero1:Genero {nome: 'Rock'})

MERGE (bruno)-[r1:ESCUTOU]->(musica1)
SET r1.vezes = 3

MERGE (musica1)-[:INTERPRETADA_POR]->(artista1)
MERGE (musica1)-[:PERTENCE_A]->(genero1);
```

### Usuária Maria e sua escuta

```cypher
MERGE (maria:Usuario {id: 3636})
SET maria.nome = 'Maria'

MERGE (musica2:Musica {titulo: 'Love Again'})
MERGE (artista2:Artista {nome: 'Dua Lipa'})
MERGE (genero2:Genero {nome: 'Pop'})

MERGE (maria)-[r2:ESCUTOU]->(musica2)
SET r2.vezes = 5

MERGE (musica2)-[:INTERPRETADA_POR]->(artista2)
MERGE (musica2)-[:PERTENCE_A]->(genero2);
```

## 7. Consultas de negócio

### 7.1 Quais músicas Bruno escutou?

```cypher
MATCH (u:Usuario {nome: "Bruno"})
      -[r:ESCUTOU]->
      (m:Musica)
RETURN u.nome AS Usuario,
       m.titulo AS Musica,
       r.vezes AS Reproducoes;
```

### 7.2 Quais músicas tiveram mais reproduções?

```cypher
MATCH (u:Usuario)-[e:ESCUTOU]->(m:Musica)
RETURN m.titulo AS musica,
       sum(e.vezes) AS total_reproducoes
ORDER BY total_reproducoes DESC;
```

### 7.3 Quais artistas estão associados a cada gênero?

```cypher
MATCH (m:Musica)-[:E_DE]->(a:Artista)
      -[:PERTENCE_A]->(g:Genero)
RETURN m.titulo AS Musica,
       a.nome AS Artista,
       g.nome AS Genero;
```

**Limitação da amostra:** há apenas uma música por gênero. Portanto, a consulta de recomendação pode retornar zero sugestões. Isso é esperado; adicione mais músicas do mesmo gênero para testar essa regra.

### 7.4 Como visualizar o padrão completo?

```cypher
MATCH (u:Usuario)-[e:ESCUTOU]->(m:Musica)
OPTIONAL MATCH (m)-[r1:INTERPRETADA_POR]->(a:Artista)
OPTIONAL MATCH (m)-[r2:PERTENCE_A]->(g:Genero)
RETURN u, e, m, r1, a, r2, g;
```

### Visualizar o esquema do banco

```cypher
CALL db.schema.visualization();
```

![Visualização do esquema no Neo4j](https://github.com/user-attachments/assets/8bd76368-26d0-4432-a36b-9b228f36485f)

## 8. Próximas melhorias

- Ampliar o dataset com mais usuários, músicas, artistas e gêneros.
- Adicionar relacionamentos `:CURTIU` e `:SEGUE`.
- Registrar a data das escutas para analisar hábitos ao longo do tempo.
- Criar recomendações com base em gêneros, artistas em comum e usuários com gostos semelhantes.
- Avaliar a qualidade das recomendações com métricas simples.

## 9. Conclusão

O projeto demonstra fundamentos de modelagem em grafos com Neo4j: criação de nós, relacionamentos, propriedades e consultas Cypher.

A amostra é pequena e didática. Com mais dados e novas regras, o modelo poderá evoluir para recomendações musicais mais relevantes.
