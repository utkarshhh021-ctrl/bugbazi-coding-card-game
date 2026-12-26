# Coding Card Game — V2 Design (Sudhara Hua Version)
*Utkarsh ke Gemini rulebook par based, Muse dwara expand kiya gaya — 27 Dec 2026*

## Core problem jo V1 me thi
1. Judge chahiye — bina judge ke game ruk jata hai, aur judge bore hota hai.
2. Sirf haath khaali karna = race hai, par beech me koi twist nahi — peeche wala player haar maan leta hai.
3. Solution likhne me time lagta hai, baaki log khaali baithe rehte hain.
4. Beginner vs pro handicap hai, par beginner ko seekhne ka reward nahi milta.

## V2 ke bade sudhaar

### 1. Judge ki zaroorat khatm — "Output Match" system
Har Problem Card ke peeche expected OUTPUT likha ho (jaise: Input 5 → Output: 1 2 3 4 5).
Player solution likhta hai, phir card palat kar output se match — khud check ho jata hai.
Challenge karne wala dusra player ho to wo "Bug Hunt" khelta hai (neeche dekho).

### 2. Points system (haath khaali + points dono)
- Round jeetne par: Problem ke level ke hisaab se points — Green 10, Yellow 20, Red 40.
- Cards girana waisa hi rahega, par game end par points bhi count honge.
- Isse peeche wala player bhi ek Red problem jeet kar wapas aa sakta hai — comeback possible.

### 3. "Bug Hunt" — dusre ki galti pakdo, points kamao
Jab koi solution dikhaye, baaki players 20 second me usme bug dhundh sakte hain.
- Bug mila aur sahi nikla: bug dhundhne wale ko +10 points, solver ko penalty card.
- Bug galat nikla: challenge karne wale ko penalty card.
Isse sab har round me active rehte hain, koi khaali nahi baithta. Seekhna bhi hota hai — dusro ka code padhna asli skill hai.

### 4. "Speed Bonus" aur "Clean Code Bonus"
- Timer ke aadhe time me sahi solution: +5 Speed Bonus.
- Bina koi extra/duplicate construct use kiye saaf solution: +5 Clean Code Bonus.
- Ek hi line (one-liner) me solution: +10 "Pro Move" bonus (sirf Yellow/Red par).

### 5. Combo aur Streak
- Lagatar 2 round jeete: Streak x2 — agle round ke points double.
- Lagatar 3 jeete: "On Fire" — ek extra Solution Card free me gira sakte ho.
- Streak todne wale ko +5 "Streak Breaker" points — sab usi ko harane me lag jayenge, maza badhega.

### 6. Team Mode (2v2) — college ke liye best
- Do-do ki team, haath shared nahi, par solution discuss kar sakte ho.
- Ek likhta hai, dusra Bug Hunt se bachata hai.
- Team points judte hain. Hostel/college me ye mode sabse zyada chalega.

### 7. "Boss Level" — har 5th round
- Har 5 round baad ek Boss Problem (Red level, bada sawal, zyada time 3 minute).
- Sab milkar bhi khel sakte hain (co-op) ya race.
- Boss jeetne par: 50 points + ek "Power Card" (koi bhi Action Card choose karo).

### 8. Naye Action Cards (Purple deck bada karo)
- **Copy-Paste:** Kisi dusre player ka gira hua card utha lo.
- **Stack Overflow:** Deck se 3 cards dekho, 1 rakho (madad dhundhna bhi skill hai).
- **Deadline Extension:** Apne liye +30 second.
- **Code Review:** Kisi ek player ka haath dekho.
- **Merge Conflict:** Do players ke haath aapas me badal do.
- **404 Not Found:** Is round ka Problem Card badal do (naya problem khulega).
- **Infinite Loop:** Ek player agle round me solution nahi de sakta (sirf Bug Hunt kar sakta hai).
- **Git Revert:** Pichla round cancel — points wapas, cards wapas. (Game me ek hi baar, sabse rare card.)
- **Rubber Duck:** Solution zor se samjhao — samjhate-samjhate khud galti pakdi to penalty nahi. (Asli programming technique hai!)
- **Deploy Friday:** Risky card — is round ke points double, par galat hua to double penalty.

### 9. Seekhne wala hissa — "Explain Karo" rule
Round jeetne wale ko apna solution 30 second me samjhana hoga.
- Samjhaya sahi: pure points.
- Nahi samjha paya: aadhe points. (Copy karke jeetna mushkil ho jayega, seekhna pakka hoga.)

### 10. Problem Cards ki categories (sirf sawal nahi, kahani bhi)
- **Real Life Problems:** "Hostel mess ka bill 4 doston me baanto", "Attendance 75% se kam hai to kitni class aur karni padegi?"
- **Debug Cards:** Galat code diya ho, bug dhundho aur theek karo.
- **Output Predict Karo:** Code diya hai, output batao (likhna nahi, sochna hai — tez round).
- **Ek Line Challenge:** Wahi kaam ek line me.
- **Bina Loop Ke:** Loop banned, recursion ya formula se karo.
Har category ka alag rang/icon — variety se game bore nahi hoga.

## Naye Game Modes (variations)
1. **Blitz Mode (10 minute):** Sirf Green/Yellow, 60 second per round, zyada points wala jeeta. Class ke beech break ke liye.
2. **Survival Mode:** 3 galti = bahar. Aakhri bacha player jeeta.
3. **Co-op Boss Mode:** Sab milkar 10 Boss Problems time par solve karo — team vs game.
4. **Draft Mode:** Shuru me cards baantne ki jagah draft — ek-ek karke apne Solution Cards chuno. Strategy badh jati hai.
5. **Exam Mode:** Sirf syllabus wale topics (college ke units) — exam se pehle revision game ban jayega.
6. **No-Code Mode (non-coders ke liye):** Solution code me nahi, aam bhasha ke steps me likho. Dost jo coding nahi jaante wo bhi khel sakte hain.
7. **Tournament Mode:** Points table, kai matches, final. College fest ke liye.

## Balancing (barabari)
- Beginner ko "Hint Token" milega — har game me 2 baar hint le sakta hai (Problem Card ke peeche chhota hint).
- Pro ko Red problems par bhi exact syntax + koi shortcut nahi (V1 wala rule rakho).
- Jo sabse peeche hai use har round ek extra card choose karne ko mile — rubber-banding, taaki koi bahut peeche na reh jaye.

## Naam ke sujhaav
1. **CodeClash** — seedha, yaad rahega
2. **BugBazi** — desi touch, funny
3. **LoopLagao** — Hinglish, college crowd ko pasand aayega
4. **Compile Karo!** — har coder ki feeling
5. **SyntaxError** — naam hi joke hai
Meri pasand: **BugBazi** ya **CodeClash**.

## Aage ke steps
1. Naam final karo.
2. Problem Cards ki list banao: Green 30, Yellow 25, Red 15, Debug 15, Output 15 = 100 problems.
3. Solution Cards: har construct ke 4-6 copies.
4. Cards print karo (Canva se design, ghar par print karke kaat lo — pehla prototype sasta rakho).
5. 4 doston ke saath playtest — kahan bore hue, kahan maza aaya, note karo.
6. Phir rulebook V2 aur cards ka final design.
