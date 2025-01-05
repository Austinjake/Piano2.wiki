`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Virtual Piano</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #222;
            margin: 0;
        }
        .piano {
            display: flex;
        }
        .key {
            width: 60px;
            height: 200px;
            margin: 2px;
            background: white;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-shadow: 0 4px rgba(0, 0, 0, 0.2);
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: flex-end;
            padding-bottom: 10px;
            font-weight: bold;
        }
        .key:active {
            background: #ddd;
        }
        .black-key {
            background: black;
            height: 120px;
            color: white;
            margin-left: -30px;
            margin-right: -30px;
            z-index: 1;
            position: relative;
        }
        .black-key:active {
            background: #333;
        }
    </style>
</head>
<body>
    <div class="piano">
        <div class="key" data-note="C">C</div>
        <div class="key black-key" data-note="C#">C#</div>
        <div class="key" data-note="D">D</div>
        <div class="key black-key" data-note="D#">D#</div>
        <div class="key" data-note="E">E</div>
        <div class="key" data-note="F">F</div>
        <div class="key black-key" data-note="F#">F#</div>
        <div class="key" data-note="G">G</div>
        <div class="key black-key" data-note="G#">G#</div>
        <div class="key" data-note="A">A</div>
        <div class="key black-key" data-note="A#">A#</div>
        <div class="key" data-note="B">B</div>
    </div>

    <script>
        const notes = {
            'C': 'C.mp3',
            'C#': 'Cs.mp3',
            'D': 'D.mp3',
            'D#': 'Ds.mp3',
            'E': 'E.mp3',
            'F': 'F.mp3',
            'F#': 'Fs.mp3',
            'G': 'G.mp3',
            'G#': 'Gs.mp3',
            'A': 'A.mp3',
            'A#': 'As.mp3',
            'B': 'B.mp3'
        };

        document.querySelectorAll('.key').forEach(key => {
            key.addEventListener('click', () => {
                const note = key.dataset.note;
                const audio = new Audio(notes[note]);
                audio.play();
            });
        });
    </script>
</body>
</html> `