
## A fork, in practice

Change, before you publish anything built from changed code:

| What | Where |
| --- | --- |
| the app's name | `android:label` in `app/AndroidManifest.xml`, the strings that name the app in `app/res/values*/strings.xml` |
| the package name | `package` in `app/AndroidManifest.xml`, and the Java package `dev.idroid.panel` |
| the icon and the boot picture | `tools/gen_logo.py` and what it writes (`app/res/drawable/ic_launcher_*.xml`, `assets/idroid-*.svg`), `BootAnimation.java` |

Questions about using the name or the picture: open an issue.

iOS and iPhone are trademarks of Apple Inc.; Android is a trademark of Google LLC. iDroid
is not affiliated with or endorsed by Apple or Google.
