## 📜 Commands

| Command                                    | Description                                      | Permission         |
|--------------------------------------------|--------------------------------------------------|--------------------|
| `/goprofile profile [player]`              | Open a player's profile.                         | `goprofile.use`    |
| `/goprofile gender male \| female`         | Choose a gender.                                 | `goprofile.use`    |
| `/goprofile like <player>`                 | Like a player.                                   | `goprofile.use`    |
| `/goprofile dislike <player>`              | Dislike a player.                                | `goprofile.use`    |
| `/goprofile unlike [admin] <player>`       | Remove your like (or all likes if `admin`).      | `goprofile.use` / `goprofile.admin` |
| `/goprofile undislike [admin] <player>`    | Remove your dislike (or all dislikes if `admin`).| `goprofile.use` / `goprofile.admin` |
| `/goprofile profile status <id> \| set <text> \| clear` | Set or clear your status.                  | `goprofile.use`    |
| `/goprofile setprofiletitle <player> <title>` | Set a custom title for a player's profile.    | `goprofile.admin`  |
| `/goprofile reload`                        | Reload the plugin's configuration.               | `goprofile.admin`  |