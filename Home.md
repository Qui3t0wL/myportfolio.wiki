<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Portfolio Dashboard — Síntese do Projecto</h1>
<h2>Visão Geral</h2>
<p>Dashboard de portfolio de investimentos pessoal, correndo em Docker Compose num LXC Proxmox. Replica e melhora um Google Sheets existente, com actualizações dinâmicas de preços e cálculos automáticos.</p>
<p><strong>Acesso:</strong> apenas local/VPN, sem autenticação.<br>
<strong>URL:</strong> <code>http://&lt;ip-lxc&gt;:8080</code></p>
<hr>
<h2>Stack Técnica</h2>

Componente | Tecnologia
-- | --
Frontend | React 18 + Recharts + React Router
Backend | FastAPI (Python 3.12)
Base de dados | PostgreSQL 16
Cache | Redis 7
Reverse proxy | Nginx
Containerização | Docker Compose


<hr>
<h2>Código do Repositório</h2>
<p>O projecto está no GitHub. Após alterações locais, fazer <code>git pull</code> no LXC antes de rebuildar.</p></body></html><!--EndFragment-->
</body>
</html>