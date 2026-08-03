W8 Training

Seu app fit. App web (PWA) de acompanhamento de treino, corrida e alimentação, construído em torno do Projeto Dezembro: um programa híbrido de 16 semanas para perder gordura, preservar massa muscular e chegar correndo 10km em dezembro.

Funcionalidades
Treino
Split semanal de 6 dias (segunda a sábado, domingo de descanso): corrida intervalada, Upper A, Lower A (dia único de perna pesada), descanso ativo, Upper B, longão + acessórios leves — separado de propósito pra corrida pesada não competir com treino de perna pesado no mesmo dia
Periodização em ondas de 4 semanas: Adaptação → Acúmulo → Intensificação → Pico + Taper da corrida
Semana de descarga automática a cada 4ª semana (reduz séries e sugere reduzir carga)
Progressão de carga: registre o peso usado em cada exercício e o app sugere a carga da próxima semana (+2,5% em semana de acúmulo, -15% em descarga)
Longão progressivo: a distância da corrida de sábado aumenta +500m por semana automaticamente, com campo pra registrar a distância real percorrida
Timer de descanso entre séries, modo treino em tela cheia
Conquistas/badges (primeiro treino, semana fechada, primeira corrida, longão, 10km conquistados, etc.)
Alimentação
Calculadora de calorias: TDEE pela fórmula Mifflin-St Jeor (peso, altura, idade, sexo, nível de atividade) menos o défice calórico escolhido, com piso de segurança em 1200kcal/dia
Diário de calorias por gramas: base de ~30 alimentos comuns com kcal/100g, calcula automático a partir da quantidade em gramas (ou alimento personalizado), com total consumido/restante do dia em tempo real
Controle de água (metas em copos) e proteína (refeições marcadas)
Checklist diário: treino concluído, proteína batida, água (3L), sono (7-8h), défice calórico
Peso e medidas
Check-in semanal de peso, cintura e quadril, com tabela das 16 semanas
Gráfico simples de evolução do peso
Calculadora de peso: estima quantas semanas faltam pra bater o peso alvo, no défice escolhido
Histórico de eventos (treinos, pesagens, longões)
Geral
Login simples (nome + e-mail), dados salvos localmente no navegador (localStorage)
Sincronização opcional na nuvem via Supabase (cole sua própria URL/anon key na aba Perfil)
Exportação de dados em JSON e CSV
PWA instalável (manifest.json + sw.js), funciona offline depois de aberto uma vez
Layout responsivo: menu lateral no desktop (estilo dashboard), barra de abas embaixo no celular
Identidade visual

Paleta alinhada à marca Adaliz: navy escuro profundo, azul elétrico como accent principal, branco, com um teal para estados de sucesso/concluído. Tipografia: Space Grotesk (títulos), Inter (texto), JetBrains Mono (números/estatísticas).

Tecnologias
HTML5 + CSS3 + JavaScript vanilla (tudo em index.html, sem build step)
localStorage para persistência local
Supabase JS SDK (opcional, só se configurado) para sincronização em nuvem
Service Worker + Web App Manifest para funcionamento como PWA
Estrutura do projeto
├── index.html       # app inteiro: HTML, CSS e JS
├── manifest.json     # manifesto do PWA (ícones, cores, nome)
├── sw.js              # service worker (cache offline)
├── favicon.ico
└── icon-*.png         # ícones em vários tamanhos
Como rodar
Baixe/clone o projeto
Abra o arquivo index.html num navegador
Pronto — não precisa de servidor nem build
Como publicar

Pra instalar como app de verdade no celular (PWA completo), o projeto precisa estar servido via HTTPS, não só aberto localmente. Opções gratuitas:

GitHub Pages: Settings → Pages → Deploy from a branch → main / root
Vercel ou Netlify: importe o repositório e publique

Depois de publicado, abra o link no celular e use "Adicionar à tela inicial" / "Instalar app".

Sobre os dados

Os dados ficam salvos localmente no navegador daquele aparelho — não há backend próprio. Isso significa:

Fechar o app/aparelho não apaga nada
Trocar de celular ou limpar os dados do navegador apaga o progresso
Recomendado exportar um backup (JSON) periodicamente pela aba Perfil
Sincronização entre aparelhos só acontece se você configurar o Supabase
Próximos passos possíveis
Login real / autenticação (hoje é só nome + e-mail)
Notificações de lembrete de treino
Gráficos de evolução mais completos (carga por exercício, tendência de cintura/quadril)
Testar a sincronização Supabase de ponta a ponta

W8 Training — Treine forte, corra até dezembro, mantenha a consistência.
