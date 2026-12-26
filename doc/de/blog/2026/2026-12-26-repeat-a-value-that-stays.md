<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Einen Wert wiederholen, der bleibt

## Motivation

- Der Knoten sandte einen Wert, wenn er sich änderte, und merkte ihn sich über das
  nächste Skript hinaus. Ein Knoten, der später verbunden wurde, erfuhr nie von einem
  Wert, der bleibt, etwa einer Lautstärke, die ein Skript als Konstante zurückgibt. Er
  spielte 5 dB zu laut

## Strategie

- Der Knoten kann nicht wissen, wer zuhört. Also sagt er alles nach einer Weile noch
  einmal

## Umsetzung

- Ein Wert, der sich nicht geändert hat, wird nach einer viertel bis halben Sekunde neu
  gesendet. Werte, die zusammen begannen, kommen in verschiedenen Blöcken wieder, damit
  kein Block viele hat
- Ein Instrument, das den Wert kennt, hört nichts: Es ist derselbe
- Die Overrides des Kerns und des Graphen in `pubspec.yaml` sind weg. Sie hielten die
  Tests bei Versionen fest, die dieses Paket nicht mehr unterstützt

## Ergebnis

- Ein nativer Test hält fest, in welchen Blöcken acht Werte wiederkommen

## Offene Punkte

- Bis zu einer halben Sekunde spielt ein neuer Knoten mit den Werten, mit denen er
  beginnt
