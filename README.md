# terceiro-projeto
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cidadania Digital: Segurança e Direitos na Web</title>
    <style>
        /* --- ESTILIZAÇÃO GERAL (CSS) --- */
        :root {
            --primary-color: #2563eb;
            --secondary-color: #1e3a8a;
            --background-color: #f8fafc;
            --card-background: #ffffff;
            --text-color: #334155;
            --text-light: #64748b;
            --alert-color: #ef4444;
            --success-color: #22c55e;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--background-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        header {
            background: linear-gradient(135deg, var(--secondary-color), var(--primary-color));
            color: white;
            padding: 3rem 1rem;
            text-align: center;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        main {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .section-card {
            background-color: var(--card-background);
            border-radius: 12px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }

        h2 {
            color: var(--secondary-color);
            margin-bottom: 1.5rem;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 0.5rem;
            font-size: 1.8rem;
        }

        .reflection-box {
            background-color: #eff6ff;
            border-left: 4px solid var(--primary-color);
            padding: 1.5rem;
            margin-bottom: 1.5rem;
            border-radius: 0 8px 8px 0;
        }

        .msg-exemplo {
            background-color: #f1f5f9;
            border: 1px dashed #cbd5e1;
            padding: 1rem;
            margin: 1rem 0;
            font-family: monospace;
            border-radius: 6px;
            color: #0f172a;
        }

        .law-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .law-card {
            border: 1px solid #e2e8f0;
            padding: 1.5rem;
            border-radius: 8px;
            transition: transform 0.2s;
        }

        .law-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
        }

        .law-card h3 {
            color: var(--primary-color);
            margin-bottom: 0.75rem;
        }

        /* --- Estilo do Exercício Prático --- */
        .scam-detector {
            background-color: #fff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 1.5rem;
            margin-top: 1rem;
        }

        .scam-msg {
            background-color: #fff1f2;
            border: 1px solid #fecdd3;
            padding: 1rem;
            border-radius: 6px;
            font-weight: 500;
            margin-bottom: 1rem;
        }

        .options-container {
            display: grid;
            gap: 0.75rem;
            margin-bottom: 1rem;
        }

        .option-btn {
            background-color: #f8fafc;
            border: 1px solid #cbd5e1;
            padding: 0.75rem 1rem;
            border-radius: 6px;
            cursor: pointer;
            text-align: left;
            font-size: 1rem;
            transition: all 0.2s;
        }

        .option-btn:hover {
            background-color: #f1f5f9;
            border-color: #94a3b8;
        }

        .btn-check {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 0.75rem 1.5rem;
            border-radius: 6px;
            font-size: 1rem;
            cursor: pointer;
            font-weight: bold;
        }

        .btn-check:hover {
            background-color: var(--secondary-color);
        }

        .result-box {
            margin-top: 1rem;
            padding: 1rem;
            border-radius: 6px;
            display: none;
            font-weight: bold;
        }

        .alert-list {
            margin-left: 1.5rem;
            margin-top: 1rem;
        }

        .alert-list li {
            margin-bottom: 0.5rem;
        }

        footer {
            text-align: center;
            padding: 2rem;
            color: var(--text-light);
            font-size: 0.9rem;
            border-top: 1px solid #e2e8f0;
            margin-top: 3rem;
        }

        @media (max-width: 600px) {
            header h1 { font-size: 1.8rem; }
            .section-card { padding: 1.25rem; }
        }
    </style>
</head>
<body>

    <header>
        <h1>Consciência Digital</h1>
        <p>Navegando com Segurança, Autonomia e Conhecimento das Leis</p>
    </header>

    <main>

        <section class="section-card">
            <h2>Uma Breve Reflexão</h2>
            <div class="reflection-box">
                <p>Imagine que você recebeu as seguintes mensagens no seu celular ou e-mail:</p>
                <div class="msg-exemplo">"Sua compra de R$53.000 foi aprovada. Se você não reconhece, clique no link abaixo para cancelar."</div>
                <div class="msg-exemplo">"Parabéns! Você ganhou R$2.000 no Pix. Resgate clicando no link abaixo."</div>
                <p><strong>Você clicaria nesses links?</strong></p>
            </div>
            <p>Mesmo sabendo do risco de golpes, a curiosidade ou o senso de urgência nos fazem hesitar. Engenharia social é justamente isso: criar mensagens manipuladoras que induzem ao erro. Se quem tem familiaridade com tecnologia pode cair, imagine quem passou a maior parte da vida longe do ambiente digital. A segurança na internet não é uma questão de falta de conhecimento, mas sim de proteção contra ambientes feitos para confundir.</p>
        </section>

        <section class="section-card">
            <h2>Quem nos protege na internet?</h2>
            <p>O Brasil possui leis robustas que garantem os nossos direitos e a nossa privacidade no ambiente virtual. Conhecer essas ferramentas nos ajuda a navegar com segurança e a orientar quem precisa de ajuda:</p>
            
            <div class="law-grid">
                <div class="law-card">
                    <h3>LGPD</h3>
                    <p><strong>Lei Geral de Proteção de Dados:</strong> Regula como empresas e instituições coletam, tratam e compartilham suas informações pessoais, exigindo transparência e segurança total dos seus dados.</p>
                </div>
                <div class="law-card">
                    <h3>Marco Civil da Internet</h3>
                    <p>Funciona como a "Constituição da Internet". Garante seus direitos de privacidade, a liberdade de expressão e estabelece regras claras sobre o consentimento para o uso de dados.</p>
                </div>
                <div class="law-card">
                    <h3>Código de Defesa do Consumidor</h3>
                    <p>Válido também para o comércio eletrônico. Protege o cidadão em compras online, garantindo, por exemplo, o <strong>direito de arrependimento</strong> (devolução em até 7 dias) para compras virtuais.</p>
                </div>
            </div>
        </section>

        <section class="section-card">
            <h2>Espaço Prático: Analise o Golpe</h2>
            <p>Observe a mensagem abaixo e selecione os principais <strong>sinais de alerta</strong> que indicam que ela é fraudulenta:</p>
            
            <div class="scam-detector">
                <div class="scam-msg">
                    ⚠️ BANCO ALERTA: Sua conta será bloqueada em 2 horas devido a uma atividade suspeita de R$5.000. Evite a multa e regularize AGORA acessando: http://banco-seguranca-atualizar-app.net/login
                </div>

                <div class="options-container">
                    <label class="option-btn">
                        <input type="checkbox" id="sign1"> Sensos de urgência ou ameaças exageradas ("será bloqueada em 2 horas", "regularize AGORA").
                    </label>
                    <label class="option-btn">
                        <input type="checkbox" id="sign2"> Links suspeitos com erros ou domínios estranhos (o link não é o site oficial do banco).
                    </label>
                    <label class="option-btn">
                        <input type="checkbox" id="sign3"> O uso da cor azul no texto.
                    </label>
                    <label class="option-btn">
                        <input type="checkbox" id="sign4"> Solicitação de dados sensíveis ou cliques imediatos por SMS/WhatsApp sem você ter solicitado.
                    </label>
                </div>

                <button class="btn-check" onclick="verificarSinais()">Validar Análise</button>
                <div id="resultado" class="result-box"></div>
            </div>

            <div style="margin-top: 1.5rem;">
                <h3>Sinais de Alerta Registrados:</h3>
                <ul class="alert-list">
                    <li><strong>Link Falso:</strong> Empresas sérias utilizam domínios oficiais (ex: .com.br do próprio banco) e canais seguros, nunca links genéricos/estranhos.</li>
                    <li><strong>Urgência Artificial:</strong> Golpistas usam o medo ou o ganho fácil para fazer a vítima agir pela emoção, sem tempo para raciocinar.</li>
                </ul>
            </div>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 - Projeto Consciência e Segurança Digital. Criado com autonomia.</p>
    </footer>

    <script>
        function verificarSinais() {
            const s1 = document.getElementById('sign1').checked;
            const s2 = document.getElementById('sign2').checked;
            const s3 = document.getElementById('sign3').checked;
            const s4 = document.getElementById('sign4').checked;
            const resultadoDiv = document.getElementById('resultado');

            // Os sinais corretos de golpe são 1, 2 e 4. O sinal 3 (cor azul) está incorreto.
            if (s1 && s2 && s4 && !s3) {
                resultadoDiv.style.display = "block";
                resultadoDiv.style.backgroundColor = "#dcfce7";
                resultadoDiv.style.color = "#15803d";
                resultadoDiv.innerText = "Excelente! Você identificou os sinais de alerta corretos. Links falsos, pressa induzida (urgência) e pedidos de cliques imediatos são a base dos golpes digitais.";
            } else {
                resultadoDiv.style.display = "block";
                resultadoDiv.style.backgroundColor = "#fee2e2";
                resultadoDiv.style.color = "#b91c1c";
                resultadoDiv.innerText = "Quase lá! Lembre-se: os principais sinais em mensagens falsas são o senso de urgência extrema, links com endereços estranhos e solicitações repentinas sem o seu pedido. Tente novamente.";
            }
        }
    </script>
</body>
</html>
