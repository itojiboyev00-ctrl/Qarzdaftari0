# Qarzdaftari0
Qarz daftari Android ilovasi
name: Qarz Daftari APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Kodni yuklash
        uses: actions/checkout@v4

      - name: Java o‘rnatish
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Gradle o‘rnatish
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9

      - name: Loyihani ochish
        run: |
          unzip QarzDaftariAndroid-loyiha.zip -d project

      - name: APK yaratish
        run: gradle -p project assembleDebug

      - name: APK saqlash
        uses: actions/upload-artifact@v4
        with:
          name: QarzDaftari-APK
          path: project/app/build/outputs/apk/debug/app-debug.apk