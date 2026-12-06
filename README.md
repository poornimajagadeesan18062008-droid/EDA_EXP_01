### Experiment 1: EDA in IPL Dataset
### Aim:
To perform Exploratory Data Analysis (EDA) on the IPL matches dataset and derive insights about matches per season, winning teams, toss decisions, and top venues.

### Algorithm / Procedure:

## 1.Import Libraries
- Import pandas for data handling.
- Import matplotlib and seaborn for visualization.
## 2.Load Dataset
- Use pd.read_csv() to load the IPL matches dataset.
- Check dataset shape using .shape.
- View first 5 rows using .head().
## 3.Matches per Season (Univariate Analysis)
- Group data by season and count matches.
- Plot a bar chart to visualize growth/decline in matches.
## 4.Top Winning Teams (Univariate Analysis)
- Use value_counts() on the winner column.
- Plot top 5 winning teams in a bar chart.
## 5.Toss Decisions (Univariate Analysis)
- Count toss decision preferences (bat vs field).
- Plot results using a bar chart.
## 6.Top Venues (Univariate Analysis)
- Count matches per venue.
- Display top 5 venues with a horizontal bar chart.
## 7.Draw Insights
- Observe patterns in toss decisions.
- Identify teams with consistent winning trends.

### Program:
```
1.
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("matches.csv")

print("Shape:", df.shape)
display(df.head())

print("Columns:", df.columns.tolist())
print(df.dtypes)

print("Unique Match ID:", df['id'].is_unique)


plt.figure(figsize=(12,5))
season_matches.plot(kind='bar')

plt.title("Number of Matches per IPL Season")
plt.xlabel("Season")
plt.ylabel("Number of Matches")
plt.xticks(rotation=45)
plt.show()

2.
print(df.isnull().sum())

df['city'] = df['city'].fillna(
    df['venue'].map({
        'Dubai International Cricket Stadium': 'Dubai',
        'Sharjah Cricket Stadium': 'Sharjah'
    })
)

df.drop_duplicates(inplace=True)

print("Missing city values:", df['city'].isnull().sum())
print("Duplicates:", df.duplicated().sum())

3.
print(df.isnull().sum())

df['city'] = df['city'].fillna(
    df['venue'].map({
        'Dubai International Cricket Stadium': 'Dubai',
        'Sharjah Cricket Stadium': 'Sharjah'
    })
)

df.drop_duplicates(inplace=True)

print("Missing city values:", df['city'].isnull().sum())
print("Duplicates:", df.duplicated().sum())

4.
# Matches per season
season_matches = df['season'].value_counts().sort_index()
print(season_matches)
print("Highest Season:", season_matches.idxmax())

# Top 5 winning teams
team_wins = df['winner'].value_counts()
print(team_wins.head(5))

# CSK match details
csk = df[df['winner'] == 'Chennai Super Kings']
display(csk)
print("Total CSK Wins:", len(csk))

plt.figure(figsize=(10,5))
sns.barplot(x=top_5_teams.index, y=top_5_teams.values)

plt.title("Top 5 Winning Teams")
plt.xlabel("Teams")
plt.ylabel("Number of Wins")
plt.xticks(rotation=45)
plt.show()

5.
# Frequency and percentage
toss_frequency = df['toss_decision'].value_counts()
toss_percentage = df['toss_decision'].value_counts(normalize=True) * 100

toss_analysis = pd.DataFrame({
    'Frequency': toss_frequency,
    'Percentage': toss_percentage.round(2)
})

display(toss_analysis)

# Season-wise toss decisions
season_toss = pd.crosstab(df['season'], df['toss_decision'])
display(season_toss)

print("Most Preferred:", toss_frequency.idxmax())

plt.figure(figsize=(6,5))
toss_frequency.plot(kind='bar')

plt.title("IPL Toss Decisions")
plt.xlabel("Toss Decision")
plt.ylabel("Frequency")
plt.xticks(rotation=0)
plt.show()

6.
# Top 5 venues
venue_matches = df['venue'].value_counts()
print(venue_matches.head(5))

# Largest winning margin
display(df.loc[[df['result_margin'].idxmax()]])

# Top 10 winning margins
display(df.nlargest(10, 'result_margin'))

# Match result frequency
print(df['result'].value_counts())


plt.figure(figsize=(10,5))
sns.barplot(x=top_5_venues.values, y=top_5_venues.index)

plt.title("Top 5 IPL Venues")
plt.xlabel("Number of Matches")
plt.ylabel("Venue")
plt.show()

7.
print("Before:", df['date'].dtype)

df['date'] = pd.to_datetime(df['date'])

print("After:", df['date'].dtype)

df['Year'] = df['date'].dt.year

display(df[['date', 'Year']].head())

8.
win_type_map = {
    'runs': 'Won by Runs',
    'wickets': 'Won by Wickets',
    'tie': 'Tie',
    'no result': 'No Result'
}

df['win_type'] = df['result'].str.lower().map(win_type_map)

df.to_csv('ipl_matches_cleaned.csv', index=False)

print("Dataset saved successfully!")

9.
print("INSIGHTS FROM IPL DATASET")

print("1. Highest matches season:", season_matches.idxmax())
print("2. Top winning team:", team_wins.idxmax())
print("3. Most preferred toss decision:", toss_frequency.idxmax())
print("4. Most popular venue:", venue_matches.idxmax())
print("5. Total CSK wins:", len(csk))

```

### Output:

1. <img width="281" height="332" alt="image" src="https://github.com/user-attachments/assets/baa5c51e-6b03-4c4c-a172-882f8b62c966" />

2. <img width="155" height="251" alt="image" src="https://github.com/user-attachments/assets/bf50bf51-b2f6-4932-a612-5bdb7ef034af" />

3. <img width="850" height="606" alt="image" src="https://github.com/user-attachments/assets/831b7cf6-dbf8-498c-9948-fd2e3897eadd" />

4. <img width="540" height="468" alt="image" src="https://github.com/user-attachments/assets/203544f5-a325-442d-b0ba-bc0c3e7702d5" />

5.<img width="1117" height="468" alt="image" src="https://github.com/user-attachments/assets/6e6e521c-b978-48d8-ac78-4a38c0cb23bf" />

6.<img width="549" height="197" alt="image" src="https://github.com/user-attachments/assets/b78a4c17-5c27-4157-8c44-9ea90fc62112" />

7. <img width="566" height="294" alt="image" src="https://github.com/user-attachments/assets/2e69d9f0-0348-4f04-88c2-6f4994b49292" />

### Result:

  Thus , the Exploratory Data Analysis (EDA) on the IPL matches dataset and derive insights about matches per season, winning teams, toss decisions, and top venues is executed successfully.

### Output:

1. <img width="281" height="332" alt="image" src="https://github.com/user-attachments/assets/baa5c51e-6b03-4c4c-a172-882f8b62c966" />

2. <img width="155" height="251" alt="image" src="https://github.com/user-attachments/assets/bf50bf51-b2f6-4932-a612-5bdb7ef034af" />

3. <img width="850" height="606" alt="image" src="https://github.com/user-attachments/assets/831b7cf6-dbf8-498c-9948-fd2e3897eadd" />

4. <img width="540" height="468" alt="image" src="https://github.com/user-attachments/assets/203544f5-a325-442d-b0ba-bc0c3e7702d5" />

5.<img width="1117" height="468" alt="image" src="https://github.com/user-attachments/assets/6e6e521c-b978-48d8-ac78-4a38c0cb23bf" />

6.<img width="549" height="197" alt="image" src="https://github.com/user-attachments/assets/b78a4c17-5c27-4157-8c44-9ea90fc62112" />

7. <img width="566" height="294" alt="image" src="https://github.com/user-attachments/assets/2e69d9f0-0348-4f04-88c2-6f4994b49292" />

### Result:

 Thus , the Exploratory Data Analysis (EDA) on the IPL matches dataset and derive insights about matches per season, winning teams, toss decisions, and top venues is executed successfully.







