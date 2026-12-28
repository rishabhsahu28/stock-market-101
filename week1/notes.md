{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "3f0a722f",
   "metadata": {},
   "source": [
    "# Week 1 · Practice Notebook\n",
    "### WiDS 6.0 · Stock Market 101 with Python\n",
    "\n",
    "**How this works**\n",
    "1. **File → Save a copy in Drive** first.\n",
    "2. Run the **Setup** cell below once.\n",
    "3. For each question, write your code where it says `None` or `# replace this line`, then run the **check** cell under it.\n",
    "   - ✅ correct · ❌ not yet, read the message · ⏳ not attempted\n",
    "4. Your goal: **every check ✅** (Q12 is an optional challenge).\n",
    "\n",
    "Stuck for more than 15 minutes on one question? Read the error's last line (Part 8 of the lesson), then ask in the group.\n",
    "\n",
    "The questions use small made-up prices so the answers are checkable. From Week 2 you'll use real NSE data."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 82,
   "id": "27f04bfa",
   "metadata": {
    "cellView": "form"
   },
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Setup done ✔  Now work through the questions.\n"
     ]
    }
   ],
   "source": [
    "# @title ▶ Setup: run this cell first (you don't need to read it)\n",
    "import math\n",
    "\n",
    "def _same(a, b, tol=1e-2):\n",
    "    if isinstance(b, float) or isinstance(a, float):\n",
    "        try:\n",
    "            return math.isclose(a, b, abs_tol=tol)\n",
    "        except TypeError:\n",
    "            return False\n",
    "    if isinstance(b, (list, tuple)) and isinstance(a, (list, tuple)):\n",
    "        return len(a) == len(b) and all(_same(x, y, tol) for x, y in zip(a, b))\n",
    "    return a == b\n",
    "\n",
    "def check(label, got, expected):\n",
    "    if got is None:\n",
    "        print(f\"⏳ {label}: not attempted yet\")\n",
    "    elif _same(got, expected):\n",
    "        print(f\"✅ {label}: correct!\")\n",
    "    else:\n",
    "        print(f\"❌ {label}: got {got!r}. Not quite, read the question again.\")\n",
    "\n",
    "def check_fn(label, fn, cases):\n",
    "    \"\"\"cases = list of (args_tuple, expected).\"\"\"\n",
    "    for args, expected in cases:\n",
    "        try:\n",
    "            got = fn(*args)\n",
    "        except Exception as e:\n",
    "            print(f\"❌ {label}: {fn.__name__}{args} raised {type(e).__name__}: {e}\")\n",
    "            return\n",
    "        if got is None:\n",
    "            print(f\"⏳ {label}: not attempted yet (your function returns None)\")\n",
    "            return\n",
    "        if not _same(got, expected):\n",
    "            print(f\"❌ {label}: {fn.__name__}{args} returned {got!r}. Expected something else.\")\n",
    "            return\n",
    "    print(f\"✅ {label}: all {len(cases)} tests passed!\")\n",
    "\n",
    "print(\"Setup done ✔  Now work through the questions.\")"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "14827d66",
   "metadata": {},
   "source": [
    "---\n",
    "## Q1 · Percentage return\n",
    "You bought a share at **₹3,200** and sold it at **₹3,456**. Store the percentage return in `q1_return` (it should be a number like `8.0`, not a string)."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 83,
   "id": "5c829430",
   "metadata": {},
   "outputs": [],
   "source": [
    "buy = 3200\n",
    "sell = 3456\n",
    "q1_return = 8.0   # replace None with your calculation"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 84,
   "id": "7dbe3c7e",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q1: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q1\", q1_return, 8.0)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "fa49f1ba",
   "metadata": {},
   "source": [
    "---\n",
    "## Q2 · f-strings\n",
    "Using an f-string, build the text `INFY.NS closed at ₹1620.50` from the variables below. The price must show **exactly 2 decimals**."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 85,
   "id": "30e5856d",
   "metadata": {},
   "outputs": [],
   "source": [
    "ticker = \"INFY.NS\"\n",
    "price = 1620.5\n",
    "q2_msg = f\"{ticker} closed at ₹{price:.2f}\"  # replace None with your calculation"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 86,
   "id": "c2953c56",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q2: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q2\", q2_msg, \"INFY.NS closed at ₹1620.50\")"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "835a1910",
   "metadata": {},
   "source": [
    "---\n",
    "## Q3 · List indexing\n",
    "From `closes`, store the **first** price, the **last** price and the **highest** price in `q3_first`, `q3_last` and `q3_high`. Use indexing and `max()`, not typing the numbers by hand!"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 87,
   "id": "ee544cb1",
   "metadata": {},
   "outputs": [],
   "source": [
    "closes = [1280, 1295, 1302, 1288, 1310, 1325, 1319]\n",
    "q3_first = closes[0]\n",
    "q3_last = closes[-1]\n",
    "q3_high = max(closes)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 88,
   "id": "938f5d32",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q3 first: correct!\n",
      "✅ Q3 last: correct!\n",
      "✅ Q3 high: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q3 first\", q3_first, 1280)\n",
    "check(\"Q3 last\", q3_last, 1319)\n",
    "check(\"Q3 high\", q3_high, 1325)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "1c9524b3",
   "metadata": {},
   "source": [
    "---\n",
    "## Q4 · Slicing and averages\n",
    "Store the **last 3** prices of `closes` (from Q3) in `q4_last3`, and their **average** in `q4_avg`."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 89,
   "id": "8a9aef76",
   "metadata": {},
   "outputs": [],
   "source": [
    "q4_last3 = closes[-3:]\n",
    "q4_avg = sum(q4_last3)/len(q4_last3)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 90,
   "id": "3382a73f",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q4 slice: correct!\n",
      "✅ Q4 average: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q4 slice\", q4_last3, [1310, 1325, 1319])\n",
    "check(\"Q4 average\", q4_avg, 1318.0)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "b46c682d",
   "metadata": {},
   "source": [
    "---\n",
    "## Q5 · Dictionaries\n",
    "Using the two dicts below:\n",
    "1. Store the **value** of your SBIN holding (shares × price) in `q5_sbin`.\n",
    "2. You buy **5 more** ITC shares. Update `holdings` so it reflects that (don't retype the whole dict).\n",
    "3. Add a new stock `\"WIPRO.NS\"` with **20** shares."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 91,
   "id": "d06024b5",
   "metadata": {},
   "outputs": [],
   "source": [
    "holdings = {\"SBIN.NS\": 40, \"ITC.NS\": 100, \"TCS.NS\": 3}\n",
    "prices = {\"SBIN.NS\": 820.0, \"ITC.NS\": 410.0, \"TCS.NS\": 3850.0, \"WIPRO.NS\": 300.0}\n",
    "\n",
    "q5_sbin = holdings[\"SBIN.NS\"]*prices[\"SBIN.NS\"]\n",
    "holdings[\"ITC.NS\"] += 5\n",
    "holdings[\"WIPRO.NS\"] = 20 "
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 92,
   "id": "42247cf1",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q5 SBIN value: correct!\n",
      "✅ Q5 ITC updated: correct!\n",
      "✅ Q5 WIPRO added: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q5 SBIN value\", q5_sbin, 32800.0)\n",
    "check(\"Q5 ITC updated\", holdings.get(\"ITC.NS\"), 105)\n",
    "check(\"Q5 WIPRO added\", holdings.get(\"WIPRO.NS\"), 20)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "bbb0d627",
   "metadata": {},
   "source": [
    "---\n",
    "## Q6 · if / elif / else\n",
    "Complete `classify_move(r)`, where `r` is a daily % return. It should **return**:\n",
    "- `\"BIG UP\"` if r > 2\n",
    "- `\"UP\"` if 0 < r ≤ 2\n",
    "- `\"FLAT\"` if r == 0\n",
    "- `\"DOWN\"` if −2 ≤ r < 0\n",
    "- `\"BIG DOWN\"` if r < −2"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 93,
   "id": "06f5eb29",
   "metadata": {},
   "outputs": [],
   "source": [
    "def classify_move(r):\n",
    "    if r>2:\n",
    "        return \"BIG UP\"\n",
    "    elif 0<r<=2:\n",
    "        return \"UP\"\n",
    "    elif r==0:\n",
    "        return \"FLAT\"\n",
    "    elif -2<=r<0:\n",
    "        return \"DOWN\"\n",
    "    else:\n",
    "        return \"BIG DOWN\""
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 94,
   "id": "ba5bbf8d",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q6: all 7 tests passed!\n"
     ]
    }
   ],
   "source": [
    "check_fn(\"Q6\", classify_move, [((3.1,), \"BIG UP\"), ((2,), \"UP\"), ((0.4,), \"UP\"), ((0,), \"FLAT\"),\n",
    "                              ((-2,), \"DOWN\"), ((-0.1,), \"DOWN\"), ((-5,), \"BIG DOWN\")])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "158edefc",
   "metadata": {},
   "source": [
    "---\n",
    "## Q7 · Counting with a loop\n",
    "`rets` holds 10 daily returns (%). Use a `for` loop to count how many were **up days** (return > 0). Store the count in `q7_up`."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 95,
   "id": "0144b52a",
   "metadata": {},
   "outputs": [],
   "source": [
    "rets = [0.5, -1.2, 0.0, 2.3, -0.4, 1.1, -2.8, 0.9, 0.2, -0.6]\n",
    "q7_up = 0\n",
    "for r in rets:\n",
    "    if r>0:\n",
    "        q7_up+=1"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 96,
   "id": "7b14e335",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q7: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q7\", q7_up, 5)"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "123cc78e",
   "metadata": {},
   "source": [
    "---\n",
    "## Q8 · Building a list with a loop\n",
    "Turn `prices8` into a list of **daily % returns**, each **rounded to 2 decimals**. Store it in `q8_returns`. There should be one fewer return than prices. Can you see why?"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 97,
   "id": "606ce928",
   "metadata": {},
   "outputs": [],
   "source": [
    "prices8 = [100, 102, 99.96, 103.95, 103.95]\n",
    "q8_returns = []\n",
    "for i in range(1,len(prices8)):\n",
    "    q8_returns.append(((prices8[i]-prices8[i-1])/prices8[i-1])*100)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 98,
   "id": "a2dc7eff",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q8: correct!\n"
     ]
    }
   ],
   "source": [
    "check(\"Q8\", q8_returns, [2.0, -2.0, 3.99, 0.0])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "9888ea65",
   "metadata": {},
   "source": [
    "---\n",
    "## Q9 · Your first function\n",
    "Write `pct_change(old, new)` so it **returns** the % change from `old` to `new`."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 99,
   "id": "d2ef9fd8",
   "metadata": {},
   "outputs": [],
   "source": [
    "def pct_change(old, new):\n",
    "    return ((new - old) / old) * 100   # replace this line"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 100,
   "id": "36461d40",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q9: all 3 tests passed!\n"
     ]
    }
   ],
   "source": [
    "check_fn(\"Q9\", pct_change, [((100, 110), 10.0), ((200, 150), -25.0), ((3200, 3456), 8.0)])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "0631bd86",
   "metadata": {},
   "source": [
    "---\n",
    "## Q10 · Portfolio value\n",
    "Write `portfolio_value(holdings, prices)`. It should loop over `holdings` and **return** the total value (Σ shares × price)."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 101,
   "id": "2c711d52",
   "metadata": {},
   "outputs": [],
   "source": [
    "def portfolio_value(holdings, prices):\n",
    "    return sum(holdings[i]*prices[i] for i in holdings)\n",
    "     # replace this line"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 102,
   "id": "eb59513c",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q10: all 3 tests passed!\n"
     ]
    }
   ],
   "source": [
    "p = {\"A\": 100.0, \"B\": 50.0, \"C\": 10.0}\n",
    "check_fn(\"Q10\", portfolio_value, [(({\"A\": 2, \"B\": 4}, p), 400.0), (({\"C\": 7}, p), 70.0), (({}, p), 0)])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "904b67a7",
   "metadata": {},
   "source": [
    "---\n",
    "## Q11 · while loops and compounding\n",
    "Write `years_to_reach(start, target, rate)`. It returns how many **whole years** it takes money to grow from `start` to at least `target` at `rate` % per year, compounded yearly. Use a `while` loop.\n",
    "\n",
    "*Example:* ₹1,00,000 at 12% reaches ₹2,00,000 after **7** years (6 years isn't quite enough)."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 103,
   "id": "06df4377",
   "metadata": {},
   "outputs": [],
   "source": [
    "def years_to_reach(start, target, rate):\n",
    "    years_to_reach = 0\n",
    "    current = start\n",
    "    while current < target:\n",
    "        current *= (1 + rate/100)\n",
    "        years_to_reach += 1\n",
    "    return years_to_reach  # replace this line"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 104,
   "id": "4121306d",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q11: all 4 tests passed!\n"
     ]
    }
   ],
   "source": [
    "check_fn(\"Q11\", years_to_reach, [((100000, 200000, 12), 7), ((1000, 1000, 5), 0), ((1000, 1100, 10), 1), ((50000, 1000000, 15), 22)])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "1b1237ec",
   "metadata": {},
   "source": [
    "---\n",
    "## ⭐ Q12 · Challenge (optional): longest winning streak\n",
    "Write `longest_streak(rets)`, which returns the **longest run of consecutive up days** (return > 0). For example `[1, 2, -1, 3, 4, 5, 0, 1]` → `3`.\n",
    "\n",
    "*Hint:* keep two counters, `current` and `best`."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 105,
   "id": "9f1905dc",
   "metadata": {},
   "outputs": [],
   "source": [
    "def longest_streak(rets):\n",
    "    streak = 0\n",
    "    list = []\n",
    "    for r in rets:\n",
    "        if r > 0:\n",
    "            streak += 1\n",
    "        elif r <= 0:\n",
    "            list.append(streak)\n",
    "            streak = 0\n",
    "    list.append(streak)\n",
    "        \n",
    "        \n",
    "            \n",
    "    return max(list)   # replace this line"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 106,
   "id": "48916f94",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "✅ Q12: all 4 tests passed!\n"
     ]
    }
   ],
   "source": [
    "check_fn(\"Q12\", longest_streak, [(([1, 2, -1, 3, 4, 5, 0, 1],), 3), (([-1, -2],), 0), (([0.5]*6,), 6), (([],), 0)])"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "11520a8b",
   "metadata": {},
   "source": [
    "---\n",
    "## 🏁 Done?\n",
    "1. **Runtime → Restart and run all**, then scroll down and confirm every check is ✅.\n",
    "2. **File → Download → Download .ipynb**.\n",
    "3. Upload it to your `stock-market-101` repo (see the **GitHub guide**)."
   ]
  }
 ],
 "metadata": {
  "colab": {
   "provenance": []
  },
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.13.14"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
