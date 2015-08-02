# Welcome to the lyricfind wiki!

## API usage

    lf = LyricFind::API.new api_key_search, api_key_display
    song = lf.get_song_info 'u2', 'one'

Check the song's attributes:

    song.lyrics
    song.instrumental
    song.artist
    song.song_name
    song.album
    song.duration
    song.snippet

