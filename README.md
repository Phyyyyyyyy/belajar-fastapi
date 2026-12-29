Mini latihan FastApi

## tech stack
- python
- FastApi
- uv

## Struktur Folder
```text
fastapi_blog/
├── src/
│   ├── fastapi_blog/
│   │   └── main.py
│   ├── static/
|   |   ├──profile_pics/
│   │   └── main.css
│   └── templates/
│       ├── home.html
│       └── layout.html
└── pyproject.toml
```

## menjalankan nya
1. install depency:
```bash
uv sync
```

2. jalankan dev server dari folder `fastapi_blog`:
```bash
uv run fastapi dev src\fastapi_blog\main.py
```

3. buka di browser:
- halaman utama: `http://127.0.0.1/8000`