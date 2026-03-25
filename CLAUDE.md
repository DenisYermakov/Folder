# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Браузерная игра «Крестики-нолики» — два HTML-файла без сборки и зависимостей.

- `tictactoe.html` — основная игра (логика, UI, ИИ)
- `about.html` — страница с правилами и описанием

## Running

Открыть `tictactoe.html` в браузере напрямую (без сервера). Навигация между страницами через относительные ссылки.

## Architecture

Весь код — vanilla HTML/CSS/JS в одном файле на страницу, без фреймворков и инструментов сборки.

**Игровая логика (`tictactoe.html`):**
- `board[]` — массив из 9 элементов (`null | 'x' | 'o'`)
- `WINS` — массив из 8 выигрышных комбинаций
- `minimax()` — рекурсивный алгоритм для ИИ (играет за `'o'`, оптимально, не проигрывает)
- `render()` — синхронизирует DOM с состоянием `board[]`
- Режим `vsAI` переключается кнопкой; ход ИИ делается с задержкой 300ms через `setTimeout`

**Дизайн:** имитация тетрадного листа с кольцами — реализована через CSS `background-image` с `linear-gradient`, псевдоэлемент `::before` и абсолютно позиционированные `.hole` div'ы.
