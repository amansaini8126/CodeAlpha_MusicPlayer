# CodeAlpha_MusicPlayer


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎵 MusicFlow Player</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            transition: all 0.3s ease;
        }

        body.dark {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: #ecf0f1;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }

        .theme-toggle {
            background: rgba(255,255,255,0.2);
            border: none;
            padding: 10px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2em;
            transition: all 0.3s ease;
        }

        .theme-toggle:hover {
            background: rgba(255,255,255,0.3);
            transform: scale(1.1);
        }

        .player {
            background: rgba(255,255,255,0.95);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            backdrop-filter: blur(10px);
            margin-bottom: 30px;
            transition: all 0.3s ease;
        }

        body.dark .player {
            background: rgba(52, 73, 94, 0.95);
            color: #ecf0f1;
        }

        .now-playing {
            text-align: center;
            margin-bottom: 30px;
        }

        .track-info h2 {
            font-size: 1.5em;
            margin-bottom: 5px;
        }

        .track-artist {
            color: #7f8c8d;
            font-size: 1.1em;
        }

        .player-controls {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-bottom: 20px;
        }

        .control-btn {
            background: linear-gradient(45deg, #667eea, #764ba2);
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            color: white;
            font-size: 1.2em;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .control-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .control-btn.play {
            width: 60px;
            height: 60px;
            font-size: 1.5em;
        }

        .progress-container {
            margin: 20px 0;
        }

        .progress-bar {
            width: 100%;
            height: 6px;
            background: #ecf0f1;
            border-radius: 3px;
            cursor: pointer;
            overflow: hidden;
        }

        .progress {
            height: 100%;
            background: linear-gradient(90deg, #667eea, #764ba2);
            width: 0%;
            transition: width 0.1s ease;
        }

        .time-display {
            display: flex;
            justify-content: space-between;
            font-size: 0.9em;
            color: #7f8c8d;
            margin-top: 5px;
        }

        .volume-container {
            display: flex;
            align-items: center;
            gap: 10px;
            justify-content: center;
        }

        .volume-slider {
            width: 100px;
            height: 4px;
            background: #ecf0f1;
            border-radius: 2px;
            outline: none;
            cursor: pointer;
        }

        .music-library {
            background: rgba(255,255,255,0.9);
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }

        body.dark .music-library {
            background: rgba(52, 73, 94, 0.9);
        }

        .library-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            border-bottom: 2px solid #ecf0f1;
        }

        .tab-btn {
            background: none;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            font-size: 1em;
            border-bottom: 2px solid transparent;
            transition: all 0.3s ease;
        }

        .tab-btn.active {
            border-bottom-color: #667eea;
            color: #667eea;
        }

        .search-box {
            width: 100%;
            padding: 12px 20px;
            border: 2px solid #ecf0f1;
            border-radius: 25px;
            font-size: 1em;
            margin-bottom: 20px;
            outline: none;
            transition: all 0.3s ease;
        }

        .search-box:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .playlist-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 0.9em;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .btn-primary {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .tracks-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 15px;
        }

        .track-card {
            background: white;
            border-radius: 15px;
            padding: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 2px solid transparent;
            position: relative;
        }

        body.dark .track-card {
            background: #34495e;
        }

        .track-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            border-color: #667eea;
        }

        .track-card.playing {
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.3);
        }

        .track-title {
            font-weight: 600;
            margin-bottom: 5px;
            font-size: 1.1em;
        }

        .track-artist-genre {
            color: #7f8c8d;
            font-size: 0.9em;
            margin-bottom: 10px;
        }

        .track-duration {
            color: #95a5a6;
            font-size: 0.85em;
        }

        .playlist-item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px;
            background: rgba(102, 126, 234, 0.1);
            border-radius: 10px;
            margin-bottom: 10px;
            cursor: move;
        }

        @media (max-width: 768px) {
            .player-controls {
                gap: 10px;
            }
            
            .control-btn {
                width: 45px;
                height: 45px;
            }
            
            .control-btn.play {
                width: 50px;
                height: 50px;
            }
            
            .tracks-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎵 MusicFlow</h1>
            <button class="theme-toggle" id="themeToggle">🌙</button>
        </div>

        <!-- Player Section -->
        <div class="player">
            <div class="now-playing">
                <div class="track-info">
                    <h2 id="currentTitle">Select a track</h2>
                    <div class="track-artist" id="currentArtist">No track selected</div>
                </div>
            </div>
            
            <div class="player-controls">
                <button class="control-btn" id="prevBtn">⏮</button>
                <button class="control-btn play" id="playPauseBtn">▶</button>
                <button class="control-btn" id="nextBtn">⏭</button>
            </div>
            
            <div class="progress-container">
                <div class="progress-bar" id="progressBar">
                    <div class="progress" id="progress"></div>
                </div>
                <div class="time-display">
                    <span id="currentTime">0:00</span>
                    <span id="duration">0:00</span>
                </div>
            </div>
            
            <div class="volume-container">
                <span>🔊</span>
                <input type="range" class="volume-slider" id="volumeSlider" min="0" max="100" value="50">
            </div>
        </div>

        <!-- Music Library -->
        <div class="music-library">
            <div class="library-tabs">
                <button class="tab-btn active" data-tab="all">All Tracks</button>
                <button class="tab-btn" data-tab="rock">Rock</button>
                <button class="tab-btn" data-tab="pop">Pop</button>
                <button class="tab-btn" data-tab="hiphop">Hip Hop</button>
            </div>
            
            <div class="playlist-controls">
                <input type="text" class="search-box" id="searchBox" placeholder="Search tracks...">
                <button class="btn btn-primary" id="addToPlaylistBtn">➕ Add to Playlist</button>
                <button class="btn btn-primary" id="savePlaylistBtn">💾 Save Playlist</button>
            </div>
            
            <div class="tracks-grid" id="tracksGrid"></div>
        </div>

        <!-- Playlist -->
        <div class="music-library" style="margin-top: 20px;">
            <h3>📋 My Playlist (<span id="playlistCount">0</span>)</h3>
            <div id="playlist"></div>
        </div>
    </div>

    <audio id="audioPlayer" preload="metadata"></audio>

    <script>
        class MusicPlayer {
            constructor() {
                this.audio = document.getElementById('audioPlayer');
                this.currentTrackIndex = 0;
                this.isPlaying = false;
                this.playlist = [];
                this.currentPlaylistIndex = -1;
                
                this.musicData = [
                    { title: "Bohemian Rhapsody", artist: "Queen", genre: "rock", duration: "5:55", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" },
                    { title: "Hotel California", artist: "Eagles", genre: "rock", duration: "6:30", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" },
                    { title: "Shape of You", artist: "Ed Sheeran", genre: "pop", duration: "3:53", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3" },
                    { title: "Blinding Lights", artist: "The Weeknd", genre: "pop", duration: "3:20", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3" },
                    { title: "Lose Yourself", artist: "Eminem", genre: "hiphop", duration: "5:26", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3" },
                    { title: "Juicy", artist: "Notorious B.I.G.", genre: "hiphop", duration: "3:46", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-6.mp3" },
                    { title: "Sweet Child O' Mine", artist: "Guns N' Roses", genre: "rock", duration: "5:56", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-7.mp3" },
                    { title: "Bad Guy", artist: "Billie Eilish", genre: "pop", duration: "3:14", src: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-8.mp3" }
                ];
                
                this.init();
            }

            init() {
                this.bindEvents();
                this.renderTracks('all');
                this.updateVolume();
            }

            bindEvents() {
                // Player controls
                document.getElementById('playPauseBtn').addEventListener('click', () => this.togglePlay());
                document.getElementById('prevBtn').addEventListener('click', () => this.prevTrack());
                document.getElementById('nextBtn').addEventListener('click', () => this.nextTrack());
                
                // Progress bar
                document.getElementById('progressBar').addEventListener('click', (e) => this.setProgress(e));
                
                // Volume
                document.getElementById('volumeSlider').addEventListener('input', (e) => this.setVolume(e.target.value));
                
                // Tabs
                document.querySelectorAll('.tab-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => this.filterTracks(e.target.dataset.tab));
                });
                
                // Search
                document.getElementById('searchBox').addEventListener('input', (e) => this.searchTracks(e.target.value));
                
                // Playlist
                document.getElementById('addToPlaylistBtn').addEventListener('click', () => this.addToPlaylist());
                document.getElementById('savePlaylistBtn').addEventListener('click', () => this.savePlaylist());
                
                // Audio events
                this.audio.addEventListener('timeupdate', () => this.updateProgress());
                this.audio.addEventListener('loadedmetadata', () => this.updateDuration());
                this.audio.addEventListener('ended', () => this.nextTrack());
                this.audio.addEventListener('play', () => this.onPlay());
                this.audio.addEventListener('pause', () => this.onPause());
                
                // Theme toggle
                document.getElementById('themeToggle').addEventListener('click', () => this.toggleTheme());
            }

            togglePlay() {
                if (this.isPlaying) {
                    this.audio.pause();
                } else {
                    this.audio.play();
                }
            }

            onPlay() {
                this.isPlaying = true;
                document.getElementById('playPauseBtn').textContent = '⏸';
            }

            onPause() {
                this.isPlaying = false;
                document.getElementById('playPauseBtn').textContent = '▶';
            }

            nextTrack() {
                if (this.playlist.length > 0 && this.currentPlaylistIndex < this.playlist.length - 1) {
                    this.currentPlaylistIndex++;
                } else {
                    this.currentTrackIndex = (this.currentTrackIndex + 1) % this.musicData.length;
                }
                this.loadTrack();
            }

            prevTrack() {
                if (this.playlist.length > 0 && this.currentPlaylistIndex > 0) {
                    this.currentPlaylistIndex--;
                } else {
                    this.currentTrackIndex = (this.currentTrackIndex - 1 + this.musicData.length) % this.musicData.length;
                }
                this.loadTrack();
            }

            loadTrack(trackIndex = null) {
                const track = trackIndex !== null ? this.musicData[trackIndex] : 
                             (this.playlist.length > 0 && this.currentPlaylistIndex >= 0 ? 
                              this.playlist[this.currentPlaylistIndex] : this.musicData[this.currentTrackIndex]);
                
                this.audio.src = track.src;
                document.getElementById('currentTitle').textContent = track.title;
                document.getElementById('currentArtist').textContent = track.artist;
                
                this.updateTrackHighlight(track);
                this.audio.load();
                this.audio.play();
            }

            updateTrackHighlight(track) {
                document.querySelectorAll('.track-card').forEach(card => {
                    card.classList.remove('playing');
                    if (card.dataset.title === track.title) {
                        card.classList.add('playing');
                    }
                });
            }

            updateProgress() {
                if (this.audio.duration) {
                    const progress = (this.audio.currentTime / this.audio.duration) * 100;
                    document.getElementById('progress').style.width = progress + '%';
                    document.getElementById('currentTime').textContent = this.formatTime(this.audio.currentTime);
                }
            }

            setProgress(e) {
                const progressBar = document.getElementById('progressBar');
                const clickX = e.offsetX;
                const width = progressBar.clientWidth;
                const duration = this.audio.duration;
                this.audio.currentTime = (clickX / width) * duration;
            }

            updateDuration() {
                document.getElementById('duration').textContent = this.formatTime(this.audio.duration);
            }

            formatTime(seconds) {
                const mins = Math.floor(seconds / 60);
                const secs = Math.floor(seconds % 60);
                return `${mins}:${secs.toString().padStart(2, '0')}`;
            }

            setVolume(volume) {
                this.audio.volume = volume / 100;
            }

            updateVolume() {
                document.getElementById('volumeSlider').value = this.audio.volume * 100;
            }

            renderTracks(filter = 'all') {
                const grid = document.getElementById('tracksGrid');
                const filteredTracks = filter === 'all' ? this.musicData : 
                                     this.musicData.filter(track => track.genre === filter);
                
                grid.innerHTML = filteredTracks.map(track => `
                    <div class="track-card" data-title="${track.title}" data-index="${this.musicData.indexOf(track)}">
                        <div class="track-title">${track.title}</div>
                        <div class="track-artist-genre">${track.artist} • ${track.genre}</div>
                        <div class="track-duration">${track.duration}</div>
                    </div>
                `).join('');

                // Add click listeners to tracks
                document.querySelectorAll('.track-card').forEach((card, index) => {
                    card.addEventListener('click', () => {
                        this.currentTrackIndex = parseInt(card.dataset.index);
                        this.currentPlaylistIndex = -1;
                        this.loadTrack(this.currentTrackIndex);
                    });
                });
            }

            filterTracks(genre) {
                document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
                event.target.classList.add('active');
                this.renderTracks(genre);
            }

            searchTracks(query) {
                const filtered = this.musicData.filter(track => 
                    track.title.toLowerCase().includes(query.toLowerCase()) ||
                    track.artist.toLowerCase().includes(query.toLowerCase())
                );
                document.getElementById('tracksGrid').innerHTML = filtered.map(track => `
                    <div class="track-card" data-title="${track.title}" data-index="${this.musicData.indexOf(track)}">
                        <div class="track-title">${track.title}</div>
                        <div class="track-artist-genre">${track.artist} • ${track.genre}</div>
                        <div class="track-duration">${track.duration}</div>
                    </div>
                `).join('');
            }

            addToPlaylist() {
                const playingTrack = this.musicData[this.currentTrackIndex];
                if (playingTrack && !this.playlist.some(t => t.title === playingTrack.title)) {
                    this.playlist.push(playingTrack);
                    this.renderPlaylist();
                }
            }

            renderPlaylist() {
                const playlistEl = document.getElementById('playlist');
                const playlistCount = document.getElementById('playlistCount');
                
                playlistEl.innerHTML = this.playlist.map((track, index) => `
                    <div class="playlist-item" data-index="${index}">
                        <span>${track.title} - ${track.artist}</span>
                        <button class="btn" style="padding: 5px 10px; font-size: 0.8em;" onclick="player.playPlaylistTrack(${index})">▶</button>
                        <button class="btn" style="padding: 5px 10px; font-size: 0.8em; background: #e74c3c; color: white;" onclick="player.removeFromPlaylist(${index})">×</button>
                    </div>
                `).join('');
                
                playlistCount.textContent = this.playlist.length;
            }

            playPlaylistTrack(index) {
                this.currentPlaylistIndex = index;
                this.loadTrack();
            }

            removeFromPlaylist(index) {
                this.playlist.splice(index, 1);
                if (this.currentPlaylistIndex >= index) {
                    this.currentPlaylistIndex--;
                }
                this.renderPlaylist();
            }

            savePlaylist() {
                localStorage.setItem('musicPlaylist', JSON.stringify(this.playlist));
                alert('Playlist saved!');
            }

            toggleTheme() {
                document.body.classList.toggle('dark');
                const toggle = document.getElementById('themeToggle');
                toggle.textContent = document.body.classList.contains('dark') ? '☀' : '🌙';
            }
        }

        // Initialize player
        const player = new MusicPlayer();

        // Expose player to global scope for playlist buttons
        window.player = player;
    </script>
</body>
</html>