### I've accidentally banned myself/someone. How can I unban them?
If you've banned their IP, for the time being you would need to edit palguard.json file and either reload the config or restart the server. If you've banned their account, you would need to remove their steamID from `Pal\Saved\SaveGames\banlist.txt` and restart the server afterwards.

---

### I cannot login as an admin, it says that admin commands are whitelist protected.
Make sure you have added your IP to palguard.json like shown on the picture. Alternatively, you can set useAdminWhitelist to false, but that is not recommended, since cheaters are known to have some kind of exploit to obtain admin password.

![AdminWhitelist](https://github.com/user-attachments/assets/01cb19a1-53c0-4a6b-b31f-f33728cdf2e1)

---

### PalGuard breaks another mod
This is usually unlikely, since PalGuard is independent of UE4SS. Make sure that PalGuard does not auto login you as admin and makes you bypass the mods "security". If you think PalGuard still breaks it, feel free to open an [Issue](https://github.com/Ultimeit/palguard/issues).

---

### My server crashes on startup.
Ensure you haven't messed up in palguard.json file, try deleting in and starting server again. If that doesn't help and this is your first time using PalGuard, I'd suggest trying installing [VC++ redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).
If it still crashes contact us on the discord or feel free to open an [Issue](https://github.com/Ultimeit/palguard/issues).
---

### I cannot see certain symbols properly in my server console.
Please use Windows Terminal (or any alternative with proper unicode support) instead of default windows console.

---

