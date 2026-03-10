# DESAFIO-QA-BEEDOO-2026
Desafio para avaliação de Analista de Qualidade Júnior

Objetivo da aplicação: Realizar o cadastro de curso;
Principais fluxos: fluxo de cadastro do curso e fluxo de lista de cursos;
Pontos do sistema considerados mais críticos para testes: A falta de acessar o sistema com usuário e senha, a validação de campos mais sensivéis como data e o campo Quantidade de vagas.

Link dos cenários de testes: https://docs.google.com/spreadsheets/d/1MCnKm-TWP1D05ATpj3VQTOYLtHF9ruFc8L69X7UV9bI/edit?usp=sharing




Bugs encontarados:
Título do bug: Exclusão de registro de curso

Passos para reproduzir: Na tela de Lista de Cursos ao tentar excluir um registro a mensagem informa que o item foi excluído com sucesso. 

Resultado atual: O processo de exclusão do item não o remove, permanecendo na listagem dos cursos

Resultado esperado: O esperado era que o item fosse removido.

Severidade ou impacto: Causa muita sujeira desnecessária na aplicação, podendo com isso tornar o sistema mais lento com o tempo, além de dificultar a busca.
