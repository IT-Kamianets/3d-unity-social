# 3d-unity-social

A social page of a business inside a game: a photo grid, an open post with likes and comments, and guest feedback. Everything is made up by the game; nothing goes online.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-social.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-social": "https://github.com/IT-Kamianets/3d-unity-social.git#v0.2.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-social/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

- `SocialPage` and `SocialPost`: posts and followers as plain data for a save. Better posts reach more people; likes grow in the days after.
- `SocialPageView`: draws the page on uGUI. The game gives the look (`ISocialSkin`, `SocialColours`) and the finished texts (`SocialContent`), so the page looks and speaks like the game.

### Status

Used by Coffee Shop Business Simulator.
