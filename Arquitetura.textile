🧱 Arquitetura do Projeto

Explica a organização geral:

program_login/
├── run.py          # Ponto de entrada
├── app_login/      # Aplicação Flask
├── templates/      # HTML (Jinja2)
├── static/         # CSS, JS, imagens


Padrão adotado (Blueprints do Flask)

Separação por módulos

Onde ficam regras de negócio vs rotas

Templates fica fora do projeto principal para facilitar uso de API