# Арабский по Пимслеру — озвучка через Piper (высокое качество)

Арабский голос: **Piper** (локально, без лимитов Microsoft)  
Русский диктор: **edge-tts** (ru-RU-DmitryNeural)

## Установка в Codespaces (один раз)

```bash
# 1. Системные зависимости
sudo apt update
sudo apt install -y ffmpeg wget

# 2. edge-tts (для русского)
pip install edge-tts

# 3. Piper (бинарник)
wget -O piper.tar.gz https://github.com/OHF-Voice/piper1-gpl/releases/download/2023.11.14-2/piper_linux_x86_64.tar.gz
tar -xzf piper.tar.gz
# бинарник появится как ./piper  (или в папке piper/)
# если он в подпапке:
# mv piper/piper .   или добавь путь в PATH

# 4. Арабский голос (мужской)
mkdir -p voices
cd voices
wget -O ar_JO-kareem-medium.onnx \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/ar/ar_JO/ar_JO-kareem-medium/ar_JO-kareem-medium.onnx"
wget -O ar_JO-kareem-medium.onnx.json \
  "https://huggingface.co/rhasspy/piper-voices/resolve/main/ar/ar_JO/ar_JO-kareem-medium/ar_JO-kareem-medium.onnx.json"
cd ..
```

Проверка:
```bash
echo "مرحبا كيف حالك" | ./piper --model voices/ar_JO-kareem-medium.onnx --output_file test.wav
ffmpeg -i test.wav -y test.mp3 && ls -l test.mp3
```

## Запуск озвучки

Если файлы лежат в корне (как часто бывает при загрузке):

```bash
# Часть 1
python3 make_audio_ar_piper.py arabic_course.html --mode both --out ./audio

# Часть 2
python3 make_audio_ar_piper.py arabic_course_2.html --mode both --out ./audio

# Часть 3
python3 make_audio_ar_piper.py arabic_course_3.html --mode both --out ./audio
```

Если структура папок сохранена:

```bash
python3 scripts/make_audio_ar_piper.py course/arabic_course_2.html --mode both --out ./audio
```

Режимы:
- `both` — арабский + билингвальный
- `ar` — только арабский
- `ar_ru` — только билингвальный

## Скачать результат

```bash
zip -r arabic_piper_audio.zip audio/
```

Потом Download в левой панели.

## Примечания

- Piper работает полностью оффлайн → нет лимитов и блокировок.
- Качество арабского заметно лучше edge-tts.
- Русский диктор остаётся DmitryNeural (очень естественный).
- Первый запуск может быть чуть дольше (загрузка моделей), потом всё кэшируется.
