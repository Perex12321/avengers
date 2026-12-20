# Avengers Mod (Forge 1.20.1)

1. Pobierz Forge MDK 1.20.1 (47.x) z files.minecraftforge.net, rozpakuj, wymaga JDK 17.
2. Usuń z MDK folder `src/main/java/com/example` oraz `src/main/resources/META-INF/mods.toml`.
3. Skopiuj `src/` z tego archiwum do MDK (scal foldery).
4. W `gradle.properties` ustaw `mod_id=avengers`, `mod_group_id=com.avengersmod`.
5. `./gradlew runClient` (test) lub `./gradlew build` -> plik w `build/libs`.

Rozgrywka: strzykawki bohaterów + stroje są w zakładce Avengers. PPM ze strzykawką = moc,
P = włącz/wyłącz moc (zmiana w Opcje > Sterowanie > Avengers), pusta strzykawka PPM = usuwa moc.
Tekstury są tymczasowe (generowane) - podmień PNG w assets/avengers/textures.
