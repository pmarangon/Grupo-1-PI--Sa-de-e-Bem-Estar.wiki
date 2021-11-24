# Banco de dados  
O banco de dados do projeto utiliza, por questões de compatibilidade e de velocidade o SGBD relacional [MySQL](https://www.mysql.com/), com as operações do mesmo sendo totalmente gerenciadas a partir do sistema PHP, particularmente pelas camadas de abstração ORM [QueryBuilder](https://laravel.com/docs/8.x/queries), [Eloquent](https://laravel.com/docs/8.x/eloquent), com ambas sendo amplamente baseadas no [Doctrine](https://www.doctrine-project.org/), todas essas sendo padrão dos frameworks Laravel, Lumen e Symfony, portanto são altamente conceituadas no ecossistema de desenvolvimento PHP.  

## Modelagem e tabelas  
Todo o banco de dados pode ser resumido em três grandes tabelas centrais, que oferecem e suportam as funcionalidades do sistema, com as demais tabelas apresentadas no diagrama sendo criadas por padrão pelo Laravel, mas não impactando diretamente na operação e no desenvolvimento do Sportzap, mas não sendo excluídas por questão de compatibilidade com as futuras versões do framework:  
- Users;  
- Grupos;  
- Questionário.  

![Modelagem lógica do banco de dados](https://github.com/pmarangon/Grupo-1-PI--Sa-de-e-Bem-Estar/blob/master/Diagramas/Imagens/Modelagem%20banco%20de%20dados.png)  