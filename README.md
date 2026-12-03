# RoleFit

Assistente local de candidaturas. Flask + Groq + JSON + Jinja2/LaTeX. Não é um serviço multiusuário: não exponha a aplicação à internet sem autenticação, proteção CSRF e isolamento do compilador.

## Windows (PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
notepad .env
.\.venv\Scripts\python.exe app.py
```

No `.env`, preencha `GROQ_API_KEY` com uma chave de https://console.groq.com/keys. Não compartilhe a chave. Acesse http://127.0.0.1:5000.

Linux/macOS: `python3 -m venv .venv`, `source .venv/bin/activate`, `pip install -r requirements.txt`, `cp .env.example .env`, edite o `.env` e execute `python app.py`.

## Uso

1. Em Meu perfil, revise o JSON inicial: contatos, datas e atividades, especialmente experiências profissionais. O perfil inicial é um rascunho baseado nas informações conhecidas; não contém seu currículo integral. A cópia `data/profile.example.json` serve de referência.
2. Cole a descrição da vaga e selecione o idioma. A IA recebe os fatos profissionais e retorna JSON; o servidor valida IDs e competências, renderiza templates fixos e escapa caracteres LaTeX. A IA ainda pode produzir inferências erradas em bullets e carta; revisão humana obrigatória.
3. Confira análise, currículo e carta. Baixe `.tex`, copie o texto ou abra no Overleaf (POST oficial `/docs` com campo `snip`; login pode ser exigido; projeto novo, não altera projetos existentes). A importação transfere os documentos ao Overleaf.
4. Para PDF local, instale MiKTeX (Windows) ou TeX Live com `geometry`, `enumitem`, `hyperref`, `glyphtounicode` e verifique `pdflatex --version`. Reinicie terminal se necessário. Se não quiser instalar, compile no Overleaf e baixe lá. O PDF local usa apenas templates fixos, sem shell escape. Não promete uma página única; revise o resultado.

O modelo padrão é `openai/gpt-oss-120b`; altere `GROQ_MODEL` no `.env` se necessário. A chave fica no back-end. A descrição e o perfil profissional (sem nome, email, telefone e links de cabeçalho) vão à Groq. Evite inserir dados confidenciais nos fatos. Não há armazenamento de candidaturas nesta versão; o perfil é persistente em JSON. A linguagem altera textos gerados e cabeçalhos, mas títulos originais do perfil são preservados.

Referências: https://console.groq.com/docs/structured-outputs e https://www.overleaf.com/devs.
