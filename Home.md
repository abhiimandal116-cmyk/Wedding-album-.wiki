Welcome to the Wedding-album- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>💍 Our Wedding Album 💍</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Roboto&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Roboto', sans-serif;
      background: linear-gradient(to bottom, #fffaf5, #ffeef2);
      text-align: center;
      color: #333;
    }
    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2.8em;
      margin: 30px 0 10px 0;
      color: #ff6f91;
    }
    p.description {
      font-size: 1.2em;
      margin-bottom: 20px;
    }
    #album {
      max-width: 90%;
      height: auto;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      transition: transform 0.3s;
    }
    #album:hover {
      transform: scale(1.02);
    }
    button {
      margin-top: 20px;
      padding: 12px 30px;
      border-radius: 10px;
      background: #ff6f91;
      color: white;
      border: none;
      font-size: 18px;
      cursor: pointer;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      transition: background 0.3s;
    }
    button:hover {
      background: #ff3f6f;
    }
    footer {
      margin-top: 40px;
      font-size: 0.9em;
      color: #777;
    }
    audio {
      display: none; /* hides player */
    }
  </style>
</head>
<body>

  <h1>💍 Our Wedding Album 💍</h1>
  <p class="description">Relive the happiest moments of our special day. Tap "Next" to view each memory. 🎶</p>

  <audio autoplay loop>
    <source src="song.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>

  <img id="album" src="photos/photo1.jpg" alt="Wedding Photo">
  <br>
  <button onclick="nextPhoto()">Next</button>

  <footer>
    &copy; 2025 Your Names. All Rights Reserved.
  </footer>

  <script>
    const photos = [
      "photos/photo1.jpg",
      "photos/photo2.jpg",
      "photos/photo3.jpg",
      "photos/photo4.jpg"
      // add more photo paths here
    ];

    let current = 0;

    function nextPhoto() {
      current = (current + 1) % photos.length;
      const album = document.getElementById("album");
      album.style.opacity = 0;
      setTimeout(() => {
        album.src = photos[current];
        album.style.opacity = 1;
      }, 200);
    }
  </script>

</body>
</html>![alt](url)