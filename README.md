# CodeAlpha_Language-translation
!pip -q install deep-translator
!pip -q install ipywidgets
!pip -q install pandas
!pip -q install gtts
!pip -q install pyperclip
import html
import time
import tempfile
import os

import pandas as pd

from deep_translator import GoogleTranslator

import ipywidgets as widgets

from IPython.display import (
    display,
    HTML,
    clear_output,
    Audio
)

from gtts import gTTS

import pyperclip
supported = GoogleTranslator().get_supported_languages(as_dict=True)

LANGUAGE_CODES = {
    language.title(): code
    for language, code in supported.items()
}

LANGUAGES = sorted(LANGUAGE_CODES.keys())

print(f"Loaded {len(LANGUAGES)} Languages Successfully.")
history = []

MAX_HISTORY = 100

translation_stats = {
    "translations": 0,
    "characters": 0,
    "words": 0,
    "time": 0
}
def translate_text(text, source, target):

    source_code = "auto" if source == "auto" else LANGUAGE_CODES[source]

    target_code = LANGUAGE_CODES[target]

    translator = GoogleTranslator(
        source=source_code,
        target=target_code
    )

    start = time.time()

    translated = translator.translate(text)

    end = time.time()

    elapsed = round(end - start, 3)

    return {
        "translation": translated,
        "time": elapsed,
        "detected_lang": source if source != "auto" else "Auto Detected"
    }
    display(HTML("""

<style>

body{
    font-family:Segoe UI;
}

/* Main Header */

.lf-header{

    background:linear-gradient(135deg,#1e3a8a,#2563eb);

    color:white;

    padding:20px;

    border-radius:15px;

    margin-bottom:15px;

    box-shadow:0px 5px 15px rgba(0,0,0,0.2);

}

.lf-header h1{

    margin:0;

    font-size:28px;

}

.lf-header p{

    margin-top:8px;

    color:#dbeafe;

}

/* Cards */

.lf-card{

    background:white;

    padding:18px;

    border-radius:15px;

    border:1px solid #e5e7eb;

    margin-top:15px;

    box-shadow:0 3px 8px rgba(0,0,0,.08);

}

/* Result */

.lf-result{

    background:#ecfdf5;

    border-left:6px solid #22c55e;

    padding:15px;

    border-radius:10px;

    font-size:17px;

    white-space:pre-wrap;

}

/* Error */

.lf-error{

    background:#fff7ed;

    border-left:6px solid #f97316;

    padding:15px;

    border-radius:10px;

}

/* Badge */

.lf-badge{

    display:inline-block;

    background:#dbeafe;

    color:#1d4ed8;

    padding:6px 12px;

    border-radius:20px;

    font-size:12px;

    font-weight:bold;

}

/* Statistics */

.lf-stats{

    display:flex;

    gap:15px;

    margin-top:15px;

    flex-wrap:wrap;

}

.stat-box{

    flex:1;

    min-width:170px;

    background:#f8fafc;

    padding:15px;

    border-radius:12px;

    text-align:center;

    border:1px solid #cbd5e1;

}

.stat-box h3{

    margin:0;

    color:#2563eb;

}

.stat-box p{

    margin:8px 0 0;

    font-size:22px;

    font-weight:bold;

}

/* History */

.lf-history{

    background:white;

    border-radius:10px;

    padding:10px;

    border:1px solid #ddd;

    margin-bottom:10px;

}

/* Footer */

.footer{

    text-align:center;

    color:gray;

    margin-top:20px;

    font-size:13px;

}

</style>

"""))
display(HTML("""

<div class="lf-header">

<h1>🌐 LinguaFlow Universal Translator</h1>

<p>

Translate between 130+ languages using Google Translate API

</p>

</div>

"""))
src_dropdown = widgets.Dropdown(

    options=["Auto Detect"] + LANGUAGES,

    value="Auto Detect",

    description="From:",

    layout=widgets.Layout(width="320px")

)

default_target = "Spanish" if "Spanish" in LANGUAGES else LANGUAGES[0]

tgt_dropdown = widgets.Dropdown(

    options=LANGUAGES,

    value=default_target,

    description="To:",

    layout=widgets.Layout(width="320px")

)swap_btn = widgets.Button(

    description="⇄ Swap",

    icon="exchange",

    button_style="info",

    layout=widgets.Layout(width="120px")

)

display(

widgets.HBox([

src_dropdown,

swap_btn,

tgt_dropdown

])

)text_input = widgets.Textarea(

    placeholder="Type or paste text here...",

    layout=widgets.Layout(

        width="100%",

        height="170px"

    )

)

display(text_input)
counter_label = widgets.HTML(
    value="<b>Characters:</b> 0 | <b>Words:</b> 0"
)

display(counter_label)

def update_counter(change):

    text = change["new"]

    characters = len(text)

    words = len(text.split())

    counter_label.value = (
        f"<b>Characters:</b> {characters} | "
        f"<b>Words:</b> {words}"
    )

text_input.observe(update_counter, names="value")
translate_btn = widgets.Button(

    description="Translate",

    icon="language",

    button_style="success"

)

clear_btn = widgets.Button(

    description="Clear",

    icon="trash",

    button_style="warning"

)

history_btn = widgets.Button(

    description="History",

    icon="history"

)

copy_btn = widgets.Button(

    description="Copy",

    icon="copy"

)

download_btn = widgets.Button(

    description="Download",

    icon="download"

)

tts_btn = widgets.Button(

    description="Speak",

    icon="volume-up"

)

export_btn = widgets.Button(

    description="Export CSV",

    icon="file"

)

display(

widgets.HBox([

translate_btn,

clear_btn,

history_btn,

copy_btn,

download_btn,

tts_btn,

export_btn

])

)out = widgets.Output()

display(out)
def on_swap(_):

    source = src_dropdown.value
    target = tgt_dropdown.value

    if source == "Auto Detect":
        return

    src_dropdown.value = target
    tgt_dropdown.value = source

swap_btn.on_click(on_swap)
def on_clear(_):

    global last_translation

    text_input.value = ""

    last_translation = ""

    with out:
        clear_output()

clear_btn.on_click(on_clear)
def on_translate(_):

    global last_translation
    global last_translation_time

    text = text_input.value.strip()

    with out:

        clear_output()

        if text == "":

            display(HTML("""
            <div class='lf-error'>
            Please enter some text to translate.
            </div>
            """))

            return

        source = src_dropdown.value
        target = tgt_dropdown.value

        if source != "Auto Detect" and source == target:

            display(HTML("""
            <div class='lf-error'>
            Source and Target languages cannot be the same.
            </div>
            """))

            return

        translate_btn.disabled = True

        try:

            display(HTML("<h4>⏳ Translating...</h4>"))

            result = translate_text(

                text=text,

                source="auto" if source=="Auto Detect" else source,

                target=target

            )

            clear_output(wait=True)

            translated = result["translation"]

            last_translation = translated
            last_translation_time = result["time"]

            translation_stats["translations"] += 1
            translation_stats["characters"] += len(text)
            translation_stats["words"] += len(text.split())
            translation_stats["time"] += result["time"]

            history.append({

                "Source Language": source,

                "Target Language": target,

                "Original Text": text,

                "Translated Text": translated,

                "Time (sec)": result["time"]

            })

            if len(history) > MAX_HISTORY:
                history.pop(0)

            display(HTML(f"""

            <div class='lf-badge'>
            Translation Time : {result["time"]} sec
            </div>

            <br><br>

            <div class='lf-result'>
            {html.escape(translated)}
            </div>

            """))

        except Exception as e:

            clear_output(wait=True)

            display(HTML(f"""

            <div class='lf-error'>

            Error<br><br>

            {html.escape(str(e))}

            </div>

            """))

        finally:

            translate_btn.disabled = False

translate_btn.on_click(on_translate)
def on_history(_):

    with out:

        clear_output()

        if len(history) == 0:

            display(HTML("<h3>No translations yet.</h3>"))

            return

        html_text = ""

        for item in reversed(history):

            html_text += f"""

            <div class='lf-history'>

            <b>{item['Source Language']}</b>

            ➜

            <b>{item['Target Language']}</b>

            <hr>

            {html.escape(item['Original Text'])}

            <br><br>

            <span style='color:green'>

            {html.escape(item['Translated Text'])}

            </span>

            <br><br>

            <small>

            {item['Time (sec)']} sec

            </small>

            </div>

            """

        display(HTML(html_text))

history_btn.on_click(on_history)
stats_output = widgets.HTML()

display(stats_output)

def update_statistics():

    stats_output.value = f"""

    <div class='lf-stats'>

        <div class='stat-box'>

            <h3>Translations</h3>

            <p>{translation_stats["translations"]}</p>

        </div>

        <div class='stat-box'>

            <h3>Characters</h3>

            <p>{translation_stats["characters"]}</p>

        </div>

        <div class='stat-box'>

            <h3>Words</h3>

            <p>{translation_stats["words"]}</p>

        </div>

        <div class='stat-box'>

            <h3>Total Time</h3>

            <p>{round(translation_stats["time"],2)} s</p>

        </div>

    </div>

    """

update_statistics()
from IPython.display import Javascript

def on_copy(_):

    if last_translation == "":

        with out:
            clear_output()

            display(HTML("""
            <div class='lf-error'>
            Nothing to copy.
            </div>
            """))

        return

    display(Javascript(f"""
    navigator.clipboard.writeText({repr(last_translation)});
    """))

    with out:
        clear_output()

        display(HTML("""
        <div class='lf-result'>
        ✅ Translation copied to clipboard.
        </div>
        """))

copy_btn.on_click(on_copy)
from IPython.display import FileLink

def on_download(_):

    if last_translation == "":

        with out:

            clear_output()

            display(HTML("""
            <div class='lf-error'>
            Nothing to download.
            </div>
            """))

        return

    filename = "translated_text.txt"

    with open(filename, "w", encoding="utf-8") as file:

        file.write(last_translation)

    with out:

        clear_output()

        display(HTML("<h4>Download Ready</h4>"))

        display(FileLink(filename))

download_btn.on_click(on_download)
def on_export(_):

    if len(history) == 0:

        with out:

            clear_output()

            display(HTML("""
            <div class='lf-error'>
            History is empty.
            </div>
            """))

        return

    df = pd.DataFrame(history)

    filename = "translation_history.csv"

    df.to_csv(filename,index=False)

    with out:

        clear_output()

        display(HTML("<h4>History Exported Successfully</h4>"))

        display(FileLink(filename))

export_btn.on_click(on_export)
def on_speak(_):

    if last_translation == "":

        with out:

            clear_output()

            display(HTML("""
            <div class='lf-error'>
            Nothing to speak.
            </div>
            """))

        return

    try:

        tts = gTTS(text=last_translation)

        filename = "speech.mp3"

        tts.save(filename)

        with out:

            clear_output()

            display(Audio(filename, autoplay=True))

    except Exception as e:

        with out:

            clear_output()

            display(HTML(f"""
            <div class='lf-error'>
            {e}
            </div>
            """))

tts_btn.on_click(on_speak)
clear_history_btn = widgets.Button(
    description="Clear History",
    icon="trash",
    button_style="danger"
)
display(widgets.HBox([
    translate_btn,
    clear_btn,
    history_btn,
    copy_btn,
    download_btn,
    tts_btn,
    export_btn,
    clear_history_btn
]))
def on_clear_history(_):

    history.clear()

    with out:

        clear_output()

        display(HTML("""
        <div class='lf-result'>
        History cleared successfully.
        </div>
        """))

clear_history_btn.on_click(on_clear_history)
dark_mode = widgets.ToggleButton(
    value=False,
    description="Dark Mode",
    icon="moon"
)

display(dark_mode)
def toggle_dark(change):

    if change["new"]:

        display(HTML("""

        <style>

        body{

            background:#121212 !important;
            color:white !important;

        }

        </style>

        """))

dark_mode.observe(toggle_dark,names="value")
display(HTML("""

<div class="footer">

<hr>

<h4>

LinguaFlow Universal Translator

</h4>

Powered by Google Translate API • Python • ipywidgets

</div>

"""))
