# If not logged in

## `*`
   - `<Navigation />`
   - `<AudioPlayerContainer />`
        - `<AudioControls />`
        - `<ProgressBar />`
        - `<AudioPlayer />`
        - `<TrackDisplay />`

## `/`
   - `TrackIndex`
       - `TrackIndexItem`
   - `PlaylistIndex`
       - `PlaylistIndexItem`
   - `AlbumIndex`
       - `AlbumIndexItem`

## `/login`
   - `<LoginForm />`
    
## `/signup`
   - `<SignUpForm />`


## `/:username`
   - `<UserView />`
   - `<TrackIndex />`
       - `<TrackIndexItem />`
   - `<PlaylistIndex />`
       - `<PlaylistIndexItem />`
   - `<AlbumIndex />`
       - `<AlbumIndexItem />`
   - `/:title`
       - `<TrackView />`
       - `/update`
            - `<TrackUpdateForm />`
## `/upload`
   - `TrackForm`
   - `NavBar`
   - `PlayBar`

## `playlists/new`
   - `PlaylistForm`
   - `NavBar`
   - `PlayBar`

## `playlists/:playlistId`
   - `TrackIndex`
       - `TrackIndexItem`
   - `NavBar`
   - `PlayBar`
## `playlists/:playlistId/edit`
   - `PlaylistForm`
   - `NavBar`
   - `PlayBar`