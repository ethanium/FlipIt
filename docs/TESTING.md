# Testing

No automated test suite yet, and no CI. A change is checked by building it and running it.

## Manual check

1. Build ([DEVELOPMENT.md](DEVELOPMENT.md)).
2. Run with `/c`: change the 12/24 hour setting, scale, DST indicator and a screen's display type and cities; close and reopen to check they were saved to `Settings.ini`.
3. Run with `/s`: check the current time screen, and the world times screen on a second monitor if there is one. Moving the mouse or pressing a key must exit.
4. Preview: install the `.scr` ([DEPLOYMENT.md](DEPLOYMENT.md)) and pick FlipIt in Windows Screen Saver Settings to see the `/p` preview.
5. Check `%LOCALAPPDATA%\FlipIt\Errors.txt` for painting errors.

`Program.cs` has a commented line that sets `Application.CurrentCulture`; uncomment it locally to check another culture's formatting, and do not commit it.
