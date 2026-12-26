name: Compilar
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 25
      - run: unzip -o *.zip -d proyecto
      - run: cd proyecto && bash gradlew build
      - uses: actions/upload-artifact@v4
        with:
          name: mod
          path: proyecto/build/libs/*.jar
