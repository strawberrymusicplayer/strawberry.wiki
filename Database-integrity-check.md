Any problems listing songs in collection or playlists can be caused by a corrupt database.
Run an integrity check on your database to make sure it is functional.


Linux:
```
sqlite3 ~/.local/share/strawberry/strawberry/strawberry.db
pragma integrity_check;

```

macOS:
```
sqlite3 ~/Library/Application\ Support/Strawberry/Strawberry/strawberry.db
pragma integrity_check;

```

For Windows:

```
cd "%PROGRAMFILES%\Strawberry Music Player\"
sqlite3 %LOCALAPPDATA%\Strawberry\Strawberry\strawberry.db
pragma integrity_check;
```

You can also remove the database file to start with a fresh new database, but you will then loose your collection setup and the playlists.

The database is in a different location based on OS:

Linux and other Unix systems except macOS:
```
~/.local/share/strawberry/strawberry/strawberry.db
```

macOS:
```
~/Library/Application\ Support/Strawberry/Strawberry/strawberry.db
```

Windows
```
%LOCALAPPDATA%\Strawberry\Strawberry\strawberry.db
```

If you still experience database corruption, it could be a faulty hard drive.
