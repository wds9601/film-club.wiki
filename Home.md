# Film Club Planning

### v1 (MVP) - Discover

- Home page
  - Show upcoming films
    - Focus is on the poster (option to watch trailer directly from this view?)
    - Limited other info (title, release date, rating?, other?)
  - Paginated, but can be infinite scroll if easy
  - Basic branding
- Film detail page
  - Show more info for the selected film (synopsis, actors, director, etc.)
  - Show poster and backdrop
  - Can play trailer(s)
  - Show if playing on streaming sites? (included in TMDB API)
  - Show if playing nearby? (not included in TMDB API)
    - Can ask user for zip code / store in a cookie without full user management
    - Hmm...
      - Fandango?
      - https://developer.tmsapi.com/docs/read/data_v1_1/movies/Movie_showtimes
- Search?
  - Search results can show mix of actor / film title, or specify one.
- Timeline View? Based on release date
  - "Coming Soon," this-actor, this-director, etc.

### v2 - Track

- User management
  - Registration -- user will claim username here
  - Login
  - Profiles
  - Settings
    - Change email, pw, username
    - Add 2FA?
- Session management
  - Cookies, CSRF prevention, CORS, etc.
- Save films to personal list(s)
  - "Public" and "Private" vs "discoverable" and "guilty pleasure"
- Timeline view of tracked films
- iCal of tracked films
- Auto-track actors and/or directors
  - Harder than it sounds...
- Notifications:
  - Tracked film nearing release, etc.
- New actions / indicators on films to indicate tracked or not

### v3 - Connect

- Add friends
  - Dual-controlled: request and approve
  - Lookup by username
  - Short-link can be sent e.g. via text
- Create groups (e.g. "Family," "Coworkers," etc.)
  - With custom properties (e.g. SFW only, etc.)
- View list overlaps
  - "Set" operations (intersection, union, etc)
  - Rank friends by most overlap
- Suggestions
  - Suggest films to friends
  - View friend's suggestions
  - Film states [untracked, friend_tracked, friend_suggested, tracked]
    - Maybe Auto-tracked features are another state?
- New icons on films to indicate friend tracked / overlapped
- Select top 3 showtimes to offer friend for viewing
