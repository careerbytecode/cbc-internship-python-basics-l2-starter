# Day 11: Project: the shopapp package

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day11.png)

> How: open Day 11 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day11.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- A package is a folder with __init__.py
- models, store, reports
- The app never writes SQL itself

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-python-basics-l2` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-python-basics-l2.git` (first time only), then `%cd cbc-internship-python-basics-l2` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p project/shopapp day-11` (it is fine if it is already there).
3. Make the file `project/shopapp/__init__.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== project/shopapp/__init__.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `project/shopapp/__init__.py`. Colab: start a new cell with the line `%%writefile project/shopapp/__init__.py`, paste the script under it and run the cell.
4. Make the file `project/shopapp/models.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== project/shopapp/models.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `project/shopapp/models.py`. Colab: start a new cell with the line `%%writefile project/shopapp/models.py`, paste the script under it and run the cell.
5. Make the file `project/shopapp/store.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== project/shopapp/store.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `project/shopapp/store.py`. Colab: start a new cell with the line `%%writefile project/shopapp/store.py`, paste the script under it and run the cell.
6. Make the file `project/shopapp/reports.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== project/shopapp/reports.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `project/shopapp/reports.py`. Colab: start a new cell with the line `%%writefile project/shopapp/reports.py`, paste the script under it and run the cell.
7. Make the file `day-11/use_app.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-11/use_app.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-11/use_app.py`. Colab: start a new cell with the line `%%writefile day-11/use_app.py`, paste the script under it and run the cell.
8. Run it from the repo folder: `python day-11/use_app.py`. Colab: `!python day-11/use_app.py`.
9. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day11.png`.
10. Open your Level 2 repo in Colab or VS Code and pull the latest files (`git pull`).
11. Make the 4 files of project/shopapp/ and day-11/use_app.py from the script.
12. Finish `day-11/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day11.png` and add the line `![output](output_day11.png)`.
13. Save it on GitHub: `git add .` then `git commit -m "Day 11: Project: the shopapp package"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
14. Open https://github.com/<your-username>/cbc-internship-python-basics-l2/tree/main/day-11 and check your files are there. Copy that address, paste it in the Day 11 box below and press Send. Day 12 opens at once.
15. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-python-basics-l2` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Build the your practice shop money app.

## Run
```
python day-11/use_app.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
