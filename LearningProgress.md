# My Store Management System – Progress Tracker

Goal: a store app that works offline, with a native-feeling desktop interface on Linux and Windows, built with Python and PySide6 (Qt 6). Phones come later, possibly with Swift or Kotlin.

Key rule: keep the core code (products, sales, database) in separate files that never import Qt. The interface is a thin layer on top.

## Phase 0: Setup Tools (1–2 days)

- [x] Install Python 3.12+ (add to PATH)
- [x] Install VS Code + Python extension
- [x] Create project folder `store-management`
- [x] Create `test.py`, print "Hello Store!" and run it
- [x] Create a GitHub account and a repository for the project
- [x] Learn basic Git: init, add, commit, push
- [x] Make the first commit with a short README

## Phase 1: Learn Python Basics (3–5 weeks)

Learn each topic and practice it until it feels automatic. Revision lives in its own file.

- [x] Learn variables, strings, numbers
- [x] Learn type casting and strings
- [x] Learn lists and dictionaries
- [x] Learn if/else and loops
- [x] Learn functions
- [ ] Learn file reading/writing, especially JSON
- [x] Learn `try/except` for bad input
- [x] Learn virtual environments (`venv`) and `pip`
- [ ] Do 3–5 Exercism exercises per week, then read community solutions
- [ ] Milestone: can write `low_stock(products, limit)` and a function that updates stock after a sale, without looking anything up

## Phase 2: Console (Text) Version (3–4 weeks)

- [ ] Design a simple menu (Add product, View, Sell, Exit)
- [ ] Write it first with functions and dictionaries
- [ ] Save/load data using a JSON file
- [ ] Handle bad input without crashing (wrong number, unknown product, not enough stock)
- [ ] Learn `pytest` and test the stock and sales calculations
- [ ] Refactor into `Product` and `Inventory` classes once it works
- [ ] Commit to Git after each small feature
- [ ] Use it with real products from the store for one week
- [ ] Milestone: fully working store in the terminal that remembers data

## Phase 3: Add SQLite Database (1–2 weeks)

- [ ] Learn basic SQLite (connect, create tables, CRUD)
- [ ] Design tables: products, sales, sale items
- [ ] Replace JSON with the database for products and sales
- [ ] Update the console app and the tests to use the database
- [ ] Milestone: data is stored safely in a `.db` file, and the core code has no interface code in it

## Phase 4: Learn PySide6 Basics (2–4 weeks)

- [ ] Install PySide6 in your virtual environment
- [ ] Follow the official Qt for Python tutorials (start with a simple window and a button)
- [ ] Practice: window with buttons, a text field, and a list
- [ ] Learn layouts (how widgets arrange themselves)
- [ ] Learn signals and slots (how a button click runs your code)
- [ ] Learn tables (`QTableWidget` first, models later)
- [ ] Try Qt Designer to draw a window, then load it in Python
- [ ] Milestone: buttons do real actions and a table shows data

## Phase 5: Planning (3–5 days)

- [ ] Create `PLAN.md` in the project
- [ ] List minimum features (MVP): Products, Inventory, Sales, Reports
- [ ] Sketch the main windows on paper or in Qt Designer
- [ ] Confirm the database tables you need
- [ ] Milestone: clear written plan of what to build

## Phase 6: Build the GUI (4–8 weeks, one window at a time)

- [ ] Main window and navigation (tabs or buttons)
- [ ] Products screen (list, add, edit, delete, search)
- [ ] Sales / point-of-sale screen
- [ ] Reports screen (simple sales summary)
- [ ] Connect the buttons to the core code and database
- [ ] Test on Ubuntu, then on Windows
- [ ] Milestone: complete graphical app that works

## Phase 7: Polish and Finish (1–2 weeks)

- [ ] Add clear error messages and low-stock alerts
- [ ] Improve the look (style, icons, spacing)
- [ ] Add a backup option for the database file
- [ ] Test with real store data
- [ ] Write a good README with screenshots for GitHub
- [ ] Milestone: app feels clean and usable

## Phase 8: Phones (later, optional)

- [ ] Decide the approach: native Swift/Kotlin app, or a small companion
- [ ] Plan how phone and PC share data (this is the hard part)
- [ ] Milestone: a first simple phone app

---

## Tips

- Check items by clicking the checkbox in Obsidian, or type `x` inside `[ ]`.
- Add notes under any item if needed.
- Tags you can use: #python #pyside6 #progress
- If you are stuck for 30–45 minutes with no progress, take a break or read a community solution, then rewrite it yourself.
