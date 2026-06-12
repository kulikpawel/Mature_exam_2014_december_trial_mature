# December 2014 Trial Matura Exam – Exercise 4 / Próbna Matura Grudzień 2014 – Zadanie 4

---

## 🇬🇧 English

### Description

This project contains a solution to **Exercise 4** from the Polish **December 2014 Trial Matura Exam**, implemented in Python using a Jupyter Notebook (`2014_December_trial_matura_exam_exercise_4.ipynb`).

The exercise analyzes the motion of an ant on a spinning disc using circular motion equations. It consists of three parts (4.1–4.3).

### Motion Equations

The position of a point moving in a circle centered at (0, 0) is described by:

```
x = r · sin(2π · t / T)
y = r · cos(2π · t / T)
```

where:
- **r** – radius of the circle
- **t** – time
- **T** – period of motion (time for one complete orbit)

### Files

| File | Description |
|------|-------------|
| `2014_December_trial_matura_exam_exercise_4.ipynb` | Jupyter Notebook with the full solution |

### Exercise Summary

**Task 4.1 – When does y become greater than x?**

Parameters: r = 5, T = 12.5, Δt = 0.05, starting from t_start = 3.

At what time (to the nearest hundredth of a second) does the ant's y-coordinate become greater than its x-coordinate?

**Result:** After **4.85 seconds** from the third second of motion.

---

**Task 4.2 – Spiral path of the ant**

An ant starts at the center of a rotating disc and moves outward at speed v along the radius, so:

```
r = v · t
```

Parameters: T = 10, Δt = 0.5, v = 1.

Plot the ant's spiral path during the first 10 seconds.

**Result:** A spiral path chart is generated with axes centered at the origin.

---

**Task 4.3 – Total length of the spiral path**

Using the same spiral motion parameters (T = 10, Δt = 0.5, v = 1), calculate the total length of the segments connecting consecutive points on the ant's path during the first 10 seconds, starting from (0, 0).

**Result:** **33.652** (accurate to 4 decimal places)

### Requirements

- Python 3.x
- Jupyter Notebook or Google Colab
- Libraries: `numpy`, `pandas`, `matplotlib`

### How to Run

```bash
# Clone the repository
git clone git@github.com:kulikpawel/your-repo-name.git
cd your-repo-name

# Open the notebook
jupyter notebook 2014_December_trial_matura_exam_exercise_4.ipynb
```

Or open directly in **Google Colab** and mount your Google Drive.

---

## 🇵🇱 Polski

### Opis

Projekt zawiera rozwiązanie **Zadania 4** z polskiej **Próbnej Matury z Grudnia 2014**, zaimplementowane w języku Python w notatniku Jupyter (`2014_December_trial_matura_exam_exercise_4.ipynb`).

Zadanie analizuje ruch mrówki na obracającym się dysku przy użyciu równań ruchu po okręgu. Składa się z trzech części (4.1–4.3).

### Równania ruchu

Położenie punktu poruszającego się po okręgu o środku w (0, 0) jest opisane przez:

```
x = r · sin(2π · t / T)
y = r · cos(2π · t / T)
```

gdzie:
- **r** – promień okręgu
- **t** – czas
- **T** – okres ruchu (czas jednego pełnego obiegu)

### Pliki

| Plik | Opis |
|------|------|
| `2014_December_trial_matura_exam_exercise_4.ipynb` | Notatnik Jupyter z pełnym rozwiązaniem |

### Streszczenie zadania

**Zadanie 4.1 – Kiedy współrzędna y staje się większa niż x?**

Parametry: r = 5, T = 12,5, Δt = 0,05, startując od t_start = 3.

Po jakim czasie (z dokładnością do setnej części sekundy) współrzędna y mrówki staje się większa niż jej współrzędna x?

**Wynik:** Po **4,85 sekundy** od trzeciej sekundy ruchu.

---

**Zadanie 4.2 – Spiralna ścieżka mrówki**

Mrówka znajdująca się w centrum obracającego się dysku zaczyna poruszać się z prędkością v wzdłuż promienia, tak że:

```
r = v · t
```

Parametry: T = 10, Δt = 0,5, v = 1.

Narysuj spiralną ścieżkę mrówki podczas pierwszych 10 sekund ruchu.

**Wynik:** Wygenerowany zostaje wykres spiralnej ścieżki z osiami wyśrodkowanymi w początku układu współrzędnych.

---

**Zadanie 4.3 – Całkowita długość ścieżki spiralnej**

Używając tych samych parametrów ruchu spiralnego (T = 10, Δt = 0,5, v = 1), oblicz całkowitą długość odcinków łączących kolejne punkty na ścieżce mrówki podczas pierwszych 10 sekund, startując od punktu (0, 0).

**Wynik:** **33,652** (z dokładnością do 4 miejsc po przecinku)

### Wymagania

- Python 3.x
- Jupyter Notebook lub Google Colab
- Biblioteki: `numpy`, `pandas`, `matplotlib`

### Jak uruchomić

```bash
# Sklonuj repozytorium
git clone git@github.com:kulikpawel/nazwa-repo.git
cd nazwa-repo

# Otwórz notatnik
jupyter notebook 2014_December_trial_matura_exam_exercise_4.ipynb
```

Lub otwórz bezpośrednio w **Google Colab** i podłącz swój Dysk Google.

---

*Rozwiązanie przygotowane w celach edukacyjnych / Solution prepared for educational purposes.*
