# Pro-streaming-app
Youtube Pro
import os
from fastapi import FastAPI, HTTPException, Query
from fastapi.responses import StreamingResponse, HTMLResponse
from fastapi.middleware.cors import CORSMiddleware
import yt_dlp
import requests
import uvicorn

app = FastAPI()

# Mengizinkan koneksi dari mana saja agar aplikasi lancar
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# 1. ROUTE UTAMA: Memanggil tampilan aplikasi Pro
@app.get("/", response_class=HTMLResponse)
def index():
    try:
        # Mencari index.html di folder utama
        with open("index.html", "r") as f:
            return f.read()
    except FileNotFoundError:
        return "<h3>Error: File index.html tidak ditemukan di folder utama!</h3>"

# 2. ROUTE PENCARIAN: Mencari video dengan mesin yt-dlp
@app.get("/search")
def search_video(q: str = Query(...)):
    ydl_opts = {
        'format': 'bestaudio/best',
        'noplaylist': True,
        'quiet': True,
        'extract_flat': True,
        'default_search': 'ytsearch5',
    }
    try:
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            info = ydl.extract_info(f"ytsearch10:{q}", download=False)
            results = []
            for entry in info['entries']:
                results.append({
                    "id": entry['id'],
                    "title": entry['title'],
                    "thumb": f"https://i.ytimg.com/vi/{entry['id']}/mqdefault.jpg"
                })
            return results
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# 3. ROUTE STREAMING: Gembok Privat 480p & Bypass Blokir
@app.get("/stream")
def stream_video(video_id: str):
    url = f"https://www.youtube.com/watch?v={video_id}"
    
    # User-Agent agar YouTube menganggap ini browser asli, bukan robot
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/119.0.0.0 Safari/537.36"
    }

    ydl_opts = {
        'format': 'best[height<=480]', # KUNCI GEMBOK 480P
        'quiet': True,
        'no_warnings': True,
        'nocheckcertificate': True,
    }

    try:
        with yt_dlp.YoutubeDL(ydl_opts) as ydl:
            info = ydl.extract_info(url, download=False)
            video_url = info.get('url')
            
            if not video_url:
                raise HTTPException(status_code=404, detail="Video URL not found")

            # Mengambil data video secara bertahap (Streaming)
            resp = requests.get(video_url, headers=headers, stream=True, timeout=15)
            
            def generate():
                for chunk in resp.iter_content(chunk_size=1024*1024): # 1MB chunks
                    if chunk:
                        yield chunk

            return StreamingResponse(
                generate(), 
                media_type="video/mp4",
                headers={"Content-Disposition": f"inline; filename={video_id}.mp4"}
            )
    except Exception as e:
        print(f"Streaming Error: {e}")
        raise HTTPException(status_code=500, detail="Gagal memuat video. YouTube mungkin memblokir IP server.")

if __name__ == "__main__":
    # Menjalankan server di port 8080 (Standar Replit)
    uvicorn.run(app, host="0.0.0.0", port=8080)
