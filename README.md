# Archive-Skrapper

![Python](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=blue)
![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)
![LibreOffice](https://img.shields.io/badge/LibreOffice-18A303?style=for-the-badge&logo=LibreOffice&logoColor=white)

Scripts em Python para coleta de metadados e download de coleções do **Internet Archive** (Archive.org), com exportação para planilhas `.xlsx`.

---

## Objetivo e Funcionalidades

- Consultar coleções do Archive.org via biblioteca `internetarchive`.
- Exportar listagens de itens e metadados para planilhas Excel (`.xlsx`) usando `pandas` e `xlsxwriter`.
- Utilitários auxiliares para manipulação de listas e texto (`matrix.py`, `playlist_audio.py`, `remove_double_lines.py`).

## Tecnologias e Requisitos

- Python 3
- Bibliotecas observadas nos scripts: `internetarchive`, `pandas`, `xlsxwriter`, `tabulate`

## Estrutura do Repositório

```text
Archive-Skrapper/
├── download_archive_colection.py   # Script principal de consulta e exportação para Excel
├── matrix.py                       # Script auxiliar
├── playlist_audio.py               # Script auxiliar para áudio/playlists
├── remove_double_lines.py          # Utilitário de limpeza de linhas duplicadas
├── skraped/                        # Planilhas .xlsx geradas por coleções
└── *.xlsx                          # Planilhas consolidadas na raiz
```

## Execução

```bash
python3 download_archive_colection.py
```

## Estado Atual e Limitações Conhecidas

- **Pouca expansão prevista:** repositório funcional de uso pontual.
- **Caminho de saída corrigido (Etapa 2):** `download_archive_colection.py` agora salva as planilhas em `skraped/` via `os.path.join("skraped", ...)` com `os.makedirs("skraped", exist_ok=True)`, eliminando o caminho absoluto Windows anterior.
- Os dois arquivos `.xlsx` não rastreados que possuíam caminho Windows literal no nome foram movidos para `skraped/`.
