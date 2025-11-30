<h2 data-start="225" data-end="246">1. <strong data-start="231" data-end="246">Visão Geral</strong></h2>
<ul data-start="247" data-end="641">
<li data-start="247" data-end="298">
<p data-start="249" data-end="298"><strong data-start="249" data-end="269">Nome do Projeto:</strong> login_flask_mariadb_docker</p>
</li>
<li data-start="299" data-end="449">
<p data-start="301" data-end="449"><strong data-start="301" data-end="315">Descrição:</strong> Sistema de login simples com Flask, MariaDB, Docker e phpMyAdmin, com segurança básica (hash de senhas, CSRF, expiração de sessão).</p>
</li>
<li data-start="450" data-end="524">
<p data-start="452" data-end="524"><strong data-start="452" data-end="462">Stack:</strong> Python 3.10, Flask, SQLAlchemy, MariaDB, Docker, phpMyAdmin</p>
</li>
<li data-start="525" data-end="641">
<p data-start="527" data-end="641"><strong data-start="527" data-end="540">Objetivo:</strong> Servir como base para aprendizado ou projetos que precisem de autenticação web com banco de dados.</p>
</li>
</ul>
<hr data-start="643" data-end="646">
<h2 data-start="648" data-end="678">2. <strong data-start="654" data-end="678">Estrutura do Projeto</strong></h2>
<pre class="overflow-visible!" data-start="679" data-end="1073"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>program_login/
│
├── flask_auth/
│   ├── app.py
│   ├── config.py
│   ├── models.py
│   ├── requirements.txt
│   │
│   ├── templates/
│   │   ├── login.html
│   │   ├── </span><span><span class="hljs-keyword">register</span></span><span>.html
│   │   ├── forgot.html
│   │   ├── reset.html
│   │   └── home.html
│   │
│   └── </span><span><span class="hljs-type">static</span></span><span>/
│       ├── favicon.ico
│       └── style.css
│
├── start.sh
├── docker-compose.yml
├── Dockerfile
└── README.md
</span></span></code></div></div></pre>
<hr data-start="1075" data-end="1078">
<h2 data-start="1080" data-end="1104">3. <strong data-start="1086" data-end="1104">Banco de Dados</strong></h2>
<ul data-start="1105" data-end="1525">
<li data-start="1105" data-end="1126">
<p data-start="1107" data-end="1126"><strong data-start="1107" data-end="1116">Tipo:</strong> MariaDB</p>
</li>
<li data-start="1127" data-end="1189">
<p data-start="1129" data-end="1189"><strong data-start="1129" data-end="1140">Acesso:</strong> via SQLAlchemy (ORM) em <code data-start="1165" data-end="1173">app.py</code> / <code data-start="1176" data-end="1187">models.py</code></p>
</li>
<li data-start="1190" data-end="1227">
<p data-start="1192" data-end="1227"><strong data-start="1192" data-end="1214">Gerenciamento Web:</strong> phpMyAdmin</p>
</li>
<li data-start="1228" data-end="1261">
<p data-start="1230" data-end="1261"><strong data-start="1230" data-end="1251">Tabela principal:</strong> <code data-start="1252" data-end="1259">users</code></p>
</li>
<li data-start="1262" data-end="1525">
<p data-start="1264" data-end="1288"><strong data-start="1264" data-end="1286">Campos principais:</strong></p>
<ul data-start="1291" data-end="1525">
<li data-start="1291" data-end="1322">
<p data-start="1293" data-end="1322"><code data-start="1293" data-end="1297">id</code> – integer, primary key</p>
</li>
<li data-start="1325" data-end="1352">
<p data-start="1327" data-end="1352"><code data-start="1327" data-end="1334">email</code> – string, único</p>
</li>
<li data-start="1355" data-end="1385">
<p data-start="1357" data-end="1385"><code data-start="1357" data-end="1367">username</code> – string, único</p>
</li>
<li data-start="1388" data-end="1418">
<p data-start="1390" data-end="1418"><code data-start="1390" data-end="1400">password</code> – string (hash)</p>
</li>
<li data-start="1421" data-end="1459">
<p data-start="1423" data-end="1459"><code data-start="1423" data-end="1431">status</code> – active/inactive/deleted</p>
</li>
<li data-start="1462" data-end="1525">
<p data-start="1464" data-end="1525"><code data-start="1464" data-end="1477">reset_token</code> e <code data-start="1480" data-end="1495">token_expires</code> – para recuperação de senha</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1527" data-end="1530">
<h2 data-start="1532" data-end="1552">4. <strong data-start="1538" data-end="1552">Como Rodar</strong></h2>
<ol data-start="1553" data-end="1639">
<li data-start="1553" data-end="1609">
<p data-start="1556" data-end="1609">Tenha o <strong data-start="1564" data-end="1574">Docker</strong> e <strong data-start="1577" data-end="1595">Docker Compose</strong> instalados.</p>
</li>
<li data-start="1610" data-end="1639">
<p data-start="1613" data-end="1639">Torne o script executável:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="1640" data-end="1669"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">chmod</span></span><span> +x start.sh
</span></span></code></div></div></pre>
<ol start="3" data-start="1670" data-end="1693">
<li data-start="1670" data-end="1693">
<p data-start="1673" data-end="1693">Execute a aplicação:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="1694" data-end="1716"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>./start.sh
</span></span></code></div></div></pre>
<ol start="4" data-start="1717" data-end="1737">
<li data-start="1717" data-end="1737">
<p data-start="1720" data-end="1737">URLs de acesso:</p>
</li>
</ol>
<ul data-start="1738" data-end="1814">
<li data-start="1738" data-end="1772">
<p data-start="1740" data-end="1772"><strong data-start="1740" data-end="1748">App:</strong> <a data-start="1749" data-end="1770" rel="noopener" target="_new" class="decorated-link" href="http://localhost:8080">http://localhost:8080<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1773" data-end="1814">
<p data-start="1775" data-end="1814"><strong data-start="1775" data-end="1790">phpMyAdmin:</strong> <a data-start="1791" data-end="1812" rel="noopener" target="_new" class="decorated-link" href="http://localhost:8081">http://localhost:8081<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<hr data-start="1816" data-end="1819">
<h2 data-start="1821" data-end="1853">5. <strong data-start="1827" data-end="1853">Segurança Implementada</strong></h2>
<ul data-start="1854" data-end="2113">
<li data-start="1854" data-end="1902">
<p data-start="1856" data-end="1902">Senhas <strong data-start="1863" data-end="1875">hashadas</strong> com <code data-start="1880" data-end="1899">werkzeug.security</code>.</p>
</li>
<li data-start="1903" data-end="1951">
<p data-start="1905" data-end="1951"><strong data-start="1905" data-end="1929">Expiração automática</strong> de sessão (30 min).</p>
</li>
<li data-start="1952" data-end="1989">
<p data-start="1954" data-end="1989"><strong data-start="1954" data-end="1971">Proteção CSRF</strong> em formulários.</p>
</li>
<li data-start="1990" data-end="2051">
<p data-start="1992" data-end="2051"><strong data-start="1992" data-end="2011">Cookies seguros</strong> (HTTPOnly e configurável para HTTPS).</p>
</li>
<li data-start="2052" data-end="2113">
<p data-start="2054" data-end="2113">Futuro: <strong data-start="2062" data-end="2095">limite de tentativas de login</strong>, <strong data-start="2097" data-end="2110">audit log</strong>.</p>
</li>
</ul>
<hr data-start="2115" data-end="2118">
<h2 data-start="2120" data-end="2146">6. <strong data-start="2126" data-end="2146">Rotas do Sistema</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Rota | Método | Descrição
-- | -- | --
/ | GET | Página inicial (home)
/login | GET/POST | Login de usuário
/register | GET/POST | Cadastro de usuário
/forgot | GET/POST | Solicitação de recuperação de senha
/reset/<token> | GET/POST | Redefinição de senha via token
/logout | POST | Logout do usuário

</div></div>
<hr data-start="2507" data-end="2510">
<h2 data-start="2512" data-end="2539">7. <strong data-start="2518" data-end="2539">Melhorias Futuras</strong></h2>
<ul data-start="2540" data-end="2784">
<li data-start="2540" data-end="2585">
<p data-start="2542" data-end="2585">Múltiplos perfis de usuário / permissões.</p>
</li>
<li data-start="2586" data-end="2638">
<p data-start="2588" data-end="2638">Registro de atividades do usuário (audit trail).</p>
</li>
<li data-start="2639" data-end="2700">
<p data-start="2641" data-end="2700">Limite de tentativas de login (prevenção de brute-force).</p>
</li>
<li data-start="2701" data-end="2744">
<p data-start="2703" data-end="2744">HTTPS completo no Docker para produção.</p>
</li>
<li data-start="2745" data-end="2784">
<p data-start="2747" data-end="2784">Internacionalização / multilínguas.</p>
</li>
</ul>
1. Visão Geral

Nome do Projeto: login_flask_mariadb_docker

Descrição: Sistema de login simples com Flask, MariaDB, Docker e phpMyAdmin, com segurança básica (hash de senhas, CSRF, expiração de sessão).

Stack: Python 3.10, Flask, SQLAlchemy, MariaDB, Docker, phpMyAdmin

Objetivo: Servir como base para aprendizado ou projetos que precisem de autenticação web com banco de dados.

2. Estrutura do Projeto
program_login/
│
├── flask_auth/
│   ├── app.py
│   ├── config.py
│   ├── models.py
│   ├── requirements.txt
│   │
│   ├── templates/
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── forgot.html
│   │   ├── reset.html
│   │   └── home.html
│   │
│   └── static/
│       ├── favicon.ico
│       └── style.css
│
├── start.sh
├── docker-compose.yml
├── Dockerfile
└── README.md

3. Banco de Dados

Tipo: MariaDB

Acesso: via SQLAlchemy (ORM) em app.py / models.py

Gerenciamento Web: phpMyAdmin

Tabela principal: users

Campos principais:

id – integer, primary key

email – string, único

username – string, único

password – string (hash)

status – active/inactive/deleted

reset_token e token_expires – para recuperação de senha

4. Como Rodar

Tenha o Docker e Docker Compose instalados.

Torne o script executável:

chmod +x start.sh


Execute a aplicação:

./start.sh


URLs de acesso:

App: http://localhost:8080/

phpMyAdmin: http://localhost:8081/

5. Segurança Implementada

Senhas hashadas com werkzeug.security.

Expiração automática de sessão (30 min).

Proteção CSRF em formulários.

Cookies seguros (HTTPOnly e configurável para HTTPS).

Futuro: limite de tentativas de login, audit log.

6. Rotas do Sistema
Rota	Método	Descrição
/	GET	Página inicial (home)
/login	GET/POST	Login de usuário
/register	GET/POST	Cadastro de usuário
/forgot	GET/POST	Solicitação de recuperação de senha
/reset/<token>	GET/POST	Redefinição de senha via token
/logout	POST	Logout do usuário
7. Melhorias Futuras

Múltiplos perfis de usuário / permissões.

HTTPS completo no Docker para produção.

Internacionalização / multilínguas.