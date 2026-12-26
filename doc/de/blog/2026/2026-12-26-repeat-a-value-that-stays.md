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
- Nicht jedes Skript will das: Eines, das einmal All Notes Off sendet, würde für immer
  jede Note beenden, und ein Controller, den der Nutzer bewegt, spränge zurück. Also ist
  es eine Einstellung

## Umsetzung

- Der Parameter `repeat` sagt, nach wie vielen Sekunden ein Wert erneut gesendet wird,
  der sich nicht geändert hat. Er ist anfangs 0, und dann ändert sich nichts
- Werte, die zusammen begannen, verteilen sich auf eine weitere Periode, es dauert also
  bis zu doppelt so lang
- Ein Instrument, das den Wert kennt, hört nichts: Es ist derselbe
- Die Overrides des Kerns und des Graphen in `pubspec.yaml` sind weg. Sie hielten die
  Tests bei Versionen fest, die dieses Paket nicht mehr unterstützt

## Ergebnis

- Ein nativer Test hält fest, in welchen Blöcken acht Werte wiederkommen

## Offene Punkte

- Bis zur ersten Wiederholung spielt ein neuer Knoten mit den Werten, mit denen er
  beginnt
