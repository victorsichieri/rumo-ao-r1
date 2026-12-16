# Rumo ao R1

Webapp de estudos para provas de residência médica.

- **Cronograma:** plano por banca, com peso dos temas (dados reais da SCMBH) e revisões espaçadas.
- **Especialidades e Temas:** 20 especialidades, 126 temas e 438 subtemas; cada subtema é marcado ao ser estudado.
- **Meu Cronograma:** o aluno registra o que estudou e escolhe os dias de descanso; as revisões R1 a R7 (1, 7, 15, 30, 60, 90 e 120 dias) caem só nos dias de estudo.
- **Progresso:** gráficos de subtemas estudados e revisões concluídas.

Cada aluno entra com Google ou e-mail e senha (Firebase Authentication), e o progresso fica salvo na conta dele (Cloud Firestore, coleção `usuarios`). Também dá para usar sem conta: aí o progresso fica só no navegador.

Acesse em: https://victorsichieri.github.io/rumo-ao-r1/
