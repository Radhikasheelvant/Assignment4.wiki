Use kidney stones dataset and perform
1.	Check if data is imbalaced or not
Ans - kidneystone = pd.read_csv('C:\\Users\\Radhika\\Downloads\\KidneyStoneDataSet.csv')
Kidneystone
kidneystone.value_counts()
k=pd.DataFrame(kidneystone)
k.head()
k.value_counts()
value_counts = k['target'].value_counts()
print('Value counts:')
print(value_counts)
	Output - Value counts:
Stone Present        45
Stone Not present    34
Name: target, dtype: int64

#Ans - As Stone present are 45 and Stone Not present are 34
#so the Data is imbalance

2.	 if it is imbalaced perform operation to make data balanced
Ans - 

3.	Feature encoding
Ans - encoded_df = pd.get_dummies(k, columns=['target'])
print(encoded_df.head())
a = encoded_df['target_Stone Not present'].value_counts()
# print the value counts
print('Value counts:')
print(a)
X = encoded_df.drop('target_Stone Not present', axis=1)
X1 = encoded_df.drop('target_Stone Present', axis=1)
y = encoded_df['target_Stone Not present']
y1 = encoded_df['target_Stone Present']

4.	Feature scalling
Ans - from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
print(X_scaled)

5.	Feature selection method
Ans - 
