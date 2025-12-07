# AI Transcript Agent

Yapay zeka destekli ses transkripsiyon uygulaması. Tarayıcı üzerinden ses kaydı alır, Whisper ile metne çevirir ve LLM ile temizler.

## Özellikler

- 🎤 Tarayıcı tabanlı ses kaydı
- 🔊 Whisper ile konuşmayı metne çevirme (lokal çalışır)
- 🤖 LLM ile metin temizleme (dolgu kelimeleri kaldırma, hataları düzeltme)
- 🔌 OpenAI API uyumlu (Ollama, LM Studio, OpenAI desteği)
- 📋 Tek tıkla panoya kopyalama

## Teknolojiler

**Backend:**
- Python 3.12+
- FastAPI
- OpenAI Whisper
- Ollama / LM Studio / OpenAI API

**Frontend:**
- React + TypeScript
- Vite

## Kurulum

### Gereksinimler

- Docker Desktop
- VS Code + Dev Containers eklentisi

### Dev Container ile Başlatma

1. VS Code'da projeyi açın
2. `Ctrl+Shift+P` → "Dev Containers: Reopen in Container"
3. İlk kurulum ~5-10 dakika sürer (model indirme dahil)

### Manuel Kurulum

```bash
# Backend
cd backend
cp .env.example .env
uv sync

# Frontend
cd frontend
npm install

# Ollama model
ollama pull llama3.1:8b
```

## Çalıştırma

**Backend:**
```bash
cd backend
uv run uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

**Frontend:**
```bash
cd frontend
npm run dev
```

Tarayıcıda `http://localhost:3000` adresini açın.

## Yapılandırma

`backend/.env` dosyasını düzenleyin:

| Değişken | Açıklama |
|----------|----------|
| `LLM_BASE_URL` | API endpoint |
| `LLM_API_KEY` | API anahtarı |
| `LLM_MODEL` | Model adı |

## Lisans

MIT
