import matplotlib.pyplot as plt
import pandas as pd

# Load the CSV file into a dataframe
df = pd.read_csv('data.csv')

# Create a new column 'Label' which combines all the factors for easy display
df['Label'] = df['MARKET'] + '-' + df['STAGE'] + '-' + df['CROP_TRAIT_TYPE_C'] + '-' + df['PROTECTION']

# Plotting
plt.figure(figsize=(15,8))
df.plot(kind='bar', x='Label', y='win_rate', figsize=(15,8))
plt.title("Win Rate Visualization")
plt.ylabel("Win Rate")
plt.xlabel("Combinations")
plt.xticks(rotation=45, ha='right')
plt.tight_layout()
plt.show()
