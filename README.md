# 📊 Expendo 
---

### 📊 Count Clients by Year and Month

Now that we have **Year** and **Month** columns, we can see how many clients joined in each period.

---


```python
# Now you can group by Year and Month
monthly_counts = Client.groupby(['Year', 'Month']).size().reset_index(name='Count')
monthly_counts
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year</th>
      <th>Month</th>
      <th>Count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2024</td>
      <td>10</td>
      <td>52</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2024</td>
      <td>11</td>
      <td>197</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2024</td>
      <td>12</td>
      <td>54</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2025</td>
      <td>1</td>
      <td>24</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2025</td>
      <td>2</td>
      <td>17</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2025</td>
      <td>3</td>
      <td>21</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2025</td>
      <td>4</td>
      <td>16</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2025</td>
      <td>5</td>
      <td>13</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2025</td>
      <td>6</td>
      <td>10</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2025</td>
      <td>7</td>
      <td>24</td>
    </tr>
    <tr>
      <th>10</th>
      <td>2025</td>
      <td>8</td>
      <td>20</td>
    </tr>
    <tr>
      <th>11</th>
      <td>2025</td>
      <td>9</td>
      <td>3</td>
    </tr>
    <tr>
      <th>12</th>
      <td>2025</td>
      <td>10</td>
      <td>3</td>
    </tr>
    <tr>
      <th>13</th>
      <td>2025</td>
      <td>11</td>
      <td>5</td>
    </tr>
    <tr>
      <th>14</th>
      <td>2025</td>
      <td>12</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
</div>



---
### 🔎Filter Data for Year 2025

Now, we focus only on the year **2025** to analyze client activity for that year.

---


```python
# Filter for Year 2025 only
df_2025 = monthly_counts[monthly_counts['Year'] == 2025].reset_index(drop=True)

df_2025
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Year</th>
      <th>Month</th>
      <th>Count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2025</td>
      <td>1</td>
      <td>24</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2025</td>
      <td>2</td>
      <td>17</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2025</td>
      <td>3</td>
      <td>21</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2025</td>
      <td>4</td>
      <td>16</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2025</td>
      <td>5</td>
      <td>13</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2025</td>
      <td>6</td>
      <td>10</td>
    </tr>
    <tr>
      <th>6</th>
      <td>2025</td>
      <td>7</td>
      <td>24</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2025</td>
      <td>8</td>
      <td>20</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2025</td>
      <td>9</td>
      <td>3</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2025</td>
      <td>10</td>
      <td>3</td>
    </tr>
    <tr>
      <th>10</th>
      <td>2025</td>
      <td>11</td>
      <td>5</td>
    </tr>
    <tr>
      <th>11</th>
      <td>2025</td>
      <td>12</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
</div>



---

### 📝 Monthly Client Creation in 2025

**High Activity Months:**  
- January and July saw the most clients created (**24 each**), suggesting strong onboarding activity during these months.

**Moderate Activity Months:**  
- February, March, April, May and August had **10–21 clients each**, showing steady but moderate client growth.

**Low Activity Months:**  
- September, October, November and December had very few new clients (**1–5 each**), indicating slower periods toward the end of the year.

**Insights:**  
- The beginning and middle of the year were the busiest for client creation.  
- The end of the year slowed down significantly, which may reflect seasonal trends or reduced marketing efforts.  
- This analysis can help the team **plan campaigns, allocate resources and understand when client growth is strongest or weakest**.  
- By looking at monthly client creation, we can clearly see **patterns in growth** and make informed decisions to improve onboarding in slower months.
  
---

---
### 📅 Filter Client Records Between Specific Dates in 2025

Here, we filter the **Client** DataFrame to include only records created in the year 2025 using exact start and end dates.

---


```python
start_date = '2025-01-01'
end_date = '2025-12-31'

# Filter the dataframe
Client_2025 = Client[(Client['CreatedOn'] >= start_date) & (Client['CreatedOn'] <= end_date)].reset_index(drop=True)

# Check the result
Client_2025
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ClientKey</th>
      <th>UUID</th>
      <th>PlanID</th>
      <th>PaymentSchedule</th>
      <th>BillingFee</th>
      <th>PaymentTotal</th>
      <th>ClaimTotal</th>
      <th>ReferalCode</th>
      <th>StaffCode</th>
      <th>AgencyCode</th>
      <th>Status</th>
      <th>StatusDate</th>
      <th>StatusHistory</th>
      <th>NextSubscriptionDate</th>
      <th>ExpiryDate</th>
      <th>LastActiveOn</th>
      <th>RegisteredBy</th>
      <th>CreatedOn</th>
      <th>CreatedBy</th>
      <th>ECard</th>
      <th>ReferredBy</th>
      <th>Comments</th>
      <th>Year</th>
      <th>Month</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>YAFJAUAH9QU0</td>
      <td>304</td>
      <td>2</td>
      <td>WEEKLY</td>
      <td>100.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>DEFAULTED</td>
      <td>2025-07-24 11:40:38</td>
      <td>[{"status":"NEW","date":"2025-01-06T10:47:34"}...</td>
      <td>2025-07-24 11:35:59</td>
      <td>None</td>
      <td>None</td>
      <td></td>
      <td>2025-01-06 10:47:34</td>
      <td>ADMIN</td>
      <td>YAFJ-AUAH-9QU0</td>
      <td></td>
      <td>None</td>
      <td>2025</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>YAFJAZH594K2</td>
      <td>305</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>DEFAULTED</td>
      <td>2025-10-01 11:33:29</td>
      <td>[{"status":"NEW","date":"2025-01-06T10:52:08"}...</td>
      <td>2025-10-01 11:28:35</td>
      <td>None</td>
      <td>None</td>
      <td>0711141894</td>
      <td>2025-01-06 10:52:08</td>
      <td>ADMIN</td>
      <td>YAFJ-AZH5-94K2</td>
      <td>0711141894</td>
      <td>None</td>
      <td>2025</td>
      <td>1</td>
    </tr>
    <tr>
      <th>2</th>
      <td>YAGLGBAIOP2V</td>
      <td>306</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>ACTIVE</td>
      <td>2025-06-04 16:15:47</td>
      <td>[{"status":"NEW","date":"2025-01-07T12:07:53"}...</td>
      <td>2025-12-10 11:37:21</td>
      <td>None</td>
      <td>None</td>
      <td></td>
      <td>2025-01-07 12:07:53</td>
      <td>ADMIN</td>
      <td>YAGL-GBAI-OP2V</td>
      <td></td>
      <td>None</td>
      <td>2025</td>
      <td>1</td>
    </tr>
    <tr>
      <th>3</th>
      <td>YAHNAJT6GK7I</td>
      <td>307</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>DEFAULTED</td>
      <td>2025-03-05 11:55:33</td>
      <td>[{"status":"NEW","date":"2025-01-08T14:36:20"}...</td>
      <td>2025-03-05 11:50:22</td>
      <td>None</td>
      <td>None</td>
      <td>0711141894</td>
      <td>2025-01-08 14:36:20</td>
      <td>ADMIN</td>
      <td>YAHN-AJT6-GK7I</td>
      <td>0711141894</td>
      <td>None</td>
      <td>2025</td>
      <td>1</td>
    </tr>
    <tr>
      <th>4</th>
      <td>YAHNATIYZKWF</td>
      <td>308</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>ACTIVE</td>
      <td>2025-06-04 16:15:26</td>
      <td>[{"status":"PENDING","date":"2025-02-12T13:28:...</td>
      <td>2025-12-10 11:37:21</td>
      <td>None</td>
      <td>None</td>
      <td></td>
      <td>2025-01-08 14:46:09</td>
      <td>ADMIN</td>
      <td>YAHN-ATIY-ZKWF</td>
      <td></td>
      <td>None</td>
      <td>2025</td>
      <td>1</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>152</th>
      <td>YKJLUXH7N3X6</td>
      <td>465</td>
      <td>2</td>
      <td>WEEKLY</td>
      <td>100.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>ACTIVE</td>
      <td>2025-11-24 11:27:03</td>
      <td>[{"status":"NEW","date":"2025-11-10T12:21:24"}...</td>
      <td>2025-12-08 11:36:17</td>
      <td>None</td>
      <td>None</td>
      <td>ADMIN</td>
      <td>2025-11-10 12:21:24</td>
      <td>ADMIN</td>
      <td>YKJL-UXH7-N3X6</td>
      <td>ADMIN</td>
      <td>None</td>
      <td>2025</td>
      <td>11</td>
    </tr>
    <tr>
      <th>153</th>
      <td>YKJPAUAN85XB</td>
      <td>466</td>
      <td>2</td>
      <td>WEEKLY</td>
      <td>100.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>ACTIVE</td>
      <td>2025-11-24 11:27:03</td>
      <td>[{"status":"NEW","date":"2025-11-10T16:47:40"}...</td>
      <td>2025-12-08 11:36:17</td>
      <td>None</td>
      <td>None</td>
      <td>ADMIN</td>
      <td>2025-11-10 16:47:40</td>
      <td>ADMIN</td>
      <td>YKJP-AUAN-85XB</td>
      <td>ADMIN</td>
      <td>None</td>
      <td>2025</td>
      <td>11</td>
    </tr>
    <tr>
      <th>154</th>
      <td>YKQPAVSEQ4DR</td>
      <td>467</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>ACTIVE</td>
      <td>2025-12-01 11:36:17</td>
      <td>[{"status":"NEW","date":"2025-11-17T16:48:19"}...</td>
      <td>2025-12-08 11:36:17</td>
      <td>None</td>
      <td>None</td>
      <td>ADMIN</td>
      <td>2025-11-17 16:48:19</td>
      <td>ADMIN</td>
      <td>YKQP-AVSE-Q4DR</td>
      <td>ADMIN</td>
      <td>None</td>
      <td>2025</td>
      <td>11</td>
    </tr>
    <tr>
      <th>155</th>
      <td>YKXKQC786R9Y</td>
      <td>468</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>PENDING</td>
      <td>2025-11-24 11:17:03</td>
      <td>[{"status":"NEW","date":"2025-11-24T11:17:03"}...</td>
      <td>2025-12-08 11:36:17</td>
      <td>None</td>
      <td>None</td>
      <td>0707735057</td>
      <td>2025-11-24 11:17:03</td>
      <td>ADMIN</td>
      <td>YKXK-QC78-6R9Y</td>
      <td>0707735057</td>
      <td>None</td>
      <td>2025</td>
      <td>11</td>
    </tr>
    <tr>
      <th>156</th>
      <td>YLAJAHAD08LU</td>
      <td>469</td>
      <td>1</td>
      <td>WEEKLY</td>
      <td>50.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>PENDING</td>
      <td>2025-12-01 10:34:30</td>
      <td>[{"status":"NEW","date":"2025-12-01T10:34:30"}...</td>
      <td>2025-12-08 10:34:31</td>
      <td>None</td>
      <td>None</td>
      <td>0707735057</td>
      <td>2025-12-01 10:34:30</td>
      <td>ADMIN</td>
      <td>YLAJ-AHAD-08LU</td>
      <td>ADMIN</td>
      <td>None</td>
      <td>2025</td>
      <td>12</td>
    </tr>
  </tbody>
</table>
<p>157 rows × 24 columns</p>
</div>



---
### 💳 Analyze Payment Schedules for 2025 Clients

Here, we are looking at the **PaymentSchedule** column to see how many clients are on each type of payment plan.

---


```python
PaymentSchedule = Client_2025['PaymentSchedule']
counter = collections.Counter(PaymentSchedule)
print(counter)
print(len(PaymentSchedule))
```

    Counter({'WEEKLY': 127, 'MONTHLY': 13, 'weekly': 11, '': 3, 'ANNUAL': 2, 'Weekly': 1})
    157
    

---
### 🧾 Client Payment Schedule (2025)

- **127 clients** are on the **WEEKLY** plan (all capital letters).  
- **13 clients** are on the **MONTHLY** plan.  
- **11 clients** are on **weekly** (lowercase), which likely means the same as "WEEKLY" but is recorded differently.  
- **2 clients** are on the **ANNUAL** plan.  
- **1 client** is on **Weekly** (first letter capitalized).  
- **3 clients** have **no payment schedule recorded** (blank entries).

### 🧠 What This Tells Us

- Most clients (**the vast majority**) prefer the **weekly payment option**.  
- There is **inconsistent formatting** in the data (e.g., "WEEKLY" vs "weekly" vs "Weekly").  
- A few records are **missing information**, indicating incomplete data entry.  

---


### 📝 Analyze Plan IDs for 2025 Clients

Here, we examine the **PlanID** column to see how many clients are on each plan.

---


```python
PlanID = Client_2025['PlanID']
counter = collections.Counter(PlanID)
print(counter)
print(len(PlanID))
```

    Counter({1: 88, 2: 69})
    157
    

---
### 🧾 Client Plan Distribution (2025)

- **88 clients** are on **Plan 1**.  
- **69 clients** are on **Plan 2**.  
- In total, there are **157 clients** in 2025.

### 🧠 What This Tells Us

- **Plan 1** is the **most popular plan** among clients created in 2025.  

---

### 📊 Analyze Client Status for 2025

Here, we examine the **Status** column to see how many clients are in each status category.

---


```python
Status = Client_2025['Status']
counter = collections.Counter(Status)
print(counter)
print(len(Status))
```

    Counter({'DEFAULTED': 78, 'ACTIVE': 61, 'FROZEN': 11, 'ARCHIVED': 4, 'PENDING': 3})
    157
    

---
### 🧾 Client Status Distribution (2025)

- **78 clients** are in **DEFAULTED** status.  
- **61 clients** are **ACTIVE**.  
- **11 clients** are **FROZEN**.  
- **4 clients** are **ARCHIVED**.  
- **3 clients** are **PENDING**.  

### 🧠 What This Tells Us

- The majority of clients in 2025 have **DEFAULTED**.  
- A significant number of clients are **ACTIVE**.  
- Smaller numbers of clients are **FROZEN, ARCHIVED, or PENDING**, showing minor activity or administrative statuses.  
- Understanding the status distribution helps in **monitoring client health, planning follow-ups, and improving collections or engagement strategies**.

---

### 📊 Cross-tabulate PlanID vs Status for 2025 Clients

Here, we create a **cross-tabulation** to see how client statuses are distributed across different plans.

---


```python
pd.crosstab(Client_2025['PlanID'], Client_2025['Status'])
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Status</th>
      <th>ACTIVE</th>
      <th>ARCHIVED</th>
      <th>DEFAULTED</th>
      <th>FROZEN</th>
      <th>PENDING</th>
    </tr>
    <tr>
      <th>PlanID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>34</td>
      <td>3</td>
      <td>41</td>
      <td>7</td>
      <td>3</td>
    </tr>
    <tr>
      <th>2</th>
      <td>27</td>
      <td>1</td>
      <td>37</td>
      <td>4</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>



---
### 📊 Result: Client Status by PlanID (2025)

| PlanID | ACTIVE | ARCHIVED | DEFAULTED | FROZEN | PENDING |
|--------|--------|----------|-----------|--------|---------|
| 1      | 34     | 3        | 41        | 7      | 3       |
| 2      | 27     | 1        | 37        | 4      | 0       |


### 🧠 What This Tells Us

- Most clients in **both plans** have **DEFAULTED**, but **Plan 1** has slightly more ACTIVE clients than Plan 2.  
- Very few clients are **ARCHIVED** or **PENDING** in either plan.  
---

### 📊 Percentage Distribution of Status by PlanID

Here, we calculate the **percentage of each status within each plan** for 2025 clients.

---


```python
pd.crosstab(Client_2025['PlanID'], Client_2025['Status'], normalize='index') * 100
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Status</th>
      <th>ACTIVE</th>
      <th>ARCHIVED</th>
      <th>DEFAULTED</th>
      <th>FROZEN</th>
      <th>PENDING</th>
    </tr>
    <tr>
      <th>PlanID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>1</th>
      <td>38.636364</td>
      <td>3.409091</td>
      <td>46.590909</td>
      <td>7.954545</td>
      <td>3.409091</td>
    </tr>
    <tr>
      <th>2</th>
      <td>39.130435</td>
      <td>1.449275</td>
      <td>53.623188</td>
      <td>5.797101</td>
      <td>0.000000</td>
    </tr>
  </tbody>
</table>
</div>



---
### 📊 Result: Percentage Distribution of Status by PlanID (2025)

| PlanID | ACTIVE   | ARCHIVED | DEFAULTED | FROZEN  | PENDING |
|--------|---------|----------|-----------|--------|---------|
| 1      | 38.64%  | 3.41%    | 46.59%    | 7.95%  | 3.41%   |
| 2      | 39.13%  | 1.45%    | 53.62%    | 5.80%  | 0.00%   |


### 🧠 What This Tells Us

- More than half of the clients in **Plan 2** have **DEFAULTED**, showing a higher risk compared to Plan 1.  
- **ACTIVE clients** make up roughly 38–39% in both plans.  
- **FROZEN, ARCHIVED, and PENDING** statuses are minimal.  
---

### 📊 Cross-tabulate PaymentSchedule vs Status for 2025 Clients

Here, we examine how client statuses are distributed across different **payment schedules**.

---


```python
pd.crosstab(Client_2025['PaymentSchedule'], Client_2025['Status'])
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Status</th>
      <th>ACTIVE</th>
      <th>ARCHIVED</th>
      <th>DEFAULTED</th>
      <th>FROZEN</th>
      <th>PENDING</th>
    </tr>
    <tr>
      <th>PaymentSchedule</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th></th>
      <td>0</td>
      <td>1</td>
      <td>2</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>ANNUAL</th>
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
      <td>1</td>
    </tr>
    <tr>
      <th>MONTHLY</th>
      <td>9</td>
      <td>1</td>
      <td>3</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>WEEKLY</th>
      <td>47</td>
      <td>2</td>
      <td>66</td>
      <td>10</td>
      <td>2</td>
    </tr>
    <tr>
      <th>Weekly</th>
      <td>0</td>
      <td>0</td>
      <td>1</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <th>weekly</th>
      <td>4</td>
      <td>0</td>
      <td>6</td>
      <td>1</td>
      <td>0</td>
    </tr>
  </tbody>
</table>
</div>



---
### 📊 Result: Client Status by Payment Schedule (2025)

| PaymentSchedule | ACTIVE | ARCHIVED | DEFAULTED | FROZEN | PENDING |
|-----------------|--------|----------|-----------|--------|---------|
| 0               | 1      | 2        | 0         | 0      | 0       |
| ANNUAL          | 1      | 0        | 0         | 0      | 1       |
| MONTHLY         | 9      | 1        | 3         | 0      | 0       |
| WEEKLY          | 47     | 2        | 66        | 10     | 2       |
| Weekly          | 0      | 0        | 1         | 0      | 0       |
| weekly          | 4      | 0        | 6         | 1      | 0       |

---

- **0 (blank)**: 1 ACTIVE, 2 ARCHIVED clients — payment schedule not recorded.  
- **ANNUAL**: 1 ACTIVE, 1 PENDING client.  
- **MONTHLY**: 9 ACTIVE, 3 DEFAULTED, 1 ARCHIVED.  
- **WEEKLY**: 47 ACTIVE, 66 DEFAULTED, 10 FROZEN, 2 ARCHIVED, 2 PENDING.  
- **Weekly / weekly**: inconsistencies in capitalization (likely the same as WEEKLY), with a few ACTIVE, DEFAULTED, and FROZEN clients.  

### 🧠 What This Tells Us

- The majority of clients are on **weekly payment schedules**, which also have the **highest number of DEFAULTED clients**.  
- **Monthly and annual payment plans** have fewer clients, with mostly ACTIVE or minor DEFAULTED cases.  
- Blank entries show that some clients **do not have a payment schedule recorded**.  

---

### 📊 Percentage Distribution of Status by Payment Schedule

Here, we calculate the **percentage of each status within each payment schedule** for 2025 clients.

---


```python
pd.crosstab(Client_2025['PaymentSchedule'], Client_2025['Status'], normalize='index') * 100
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th>Status</th>
      <th>ACTIVE</th>
      <th>ARCHIVED</th>
      <th>DEFAULTED</th>
      <th>FROZEN</th>
      <th>PENDING</th>
    </tr>
    <tr>
      <th>PaymentSchedule</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th></th>
      <td>0.000000</td>
      <td>33.333333</td>
      <td>66.666667</td>
      <td>0.000000</td>
      <td>0.000000</td>
    </tr>
    <tr>
      <th>ANNUAL</th>
      <td>50.000000</td>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>50.000000</td>
    </tr>
    <tr>
      <th>MONTHLY</th>
      <td>69.230769</td>
      <td>7.692308</td>
      <td>23.076923</td>
      <td>0.000000</td>
      <td>0.000000</td>
    </tr>
    <tr>
      <th>WEEKLY</th>
      <td>37.007874</td>
      <td>1.574803</td>
      <td>51.968504</td>
      <td>7.874016</td>
      <td>1.574803</td>
    </tr>
    <tr>
      <th>Weekly</th>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>100.000000</td>
      <td>0.000000</td>
      <td>0.000000</td>
    </tr>
    <tr>
      <th>weekly</th>
      <td>36.363636</td>
      <td>0.000000</td>
      <td>54.545455</td>
      <td>9.090909</td>
      <td>0.000000</td>
    </tr>
  </tbody>
</table>
</div>



---
### 🧾 Percentage Distribution of Status by Payment Schedule (2025)

- **0 (blank)**: 33% ACTIVE, 67% ARCHIVED — missing payment schedule.  
- **ANNUAL**: 50% ACTIVE, 50% PENDING — small number of clients split between active and pending.  
- **MONTHLY**: Majority ACTIVE (69%), some DEFAULTED (23%), and a few ARCHIVED (8%).  
- **WEEKLY**: 37% ACTIVE, 52% DEFAULTED, 7.9% FROZEN, 1.6% ARCHIVED, 1.6% PENDING — most clients defaulted here.  
- **Weekly / weekly**: Slight capitalization differences lead to separate entries, but patterns are similar to WEEKLY — many DEFAULTED clients, fewer ACTIVE or FROZEN.

### 🧠 What This Tells Us

- **Weekly payment schedules** have the **highest proportion of DEFAULTED clients**, highlighting a potential risk area.  
- **Monthly and annual schedules** show better ACTIVE-to-DEFAULTED ratios.  
- **Inconsistent capitalization** (WEEKLY vs Weekly vs weekly) splits the data and should be cleaned for accurate reporting.  
- Blank or missing entries reveal that some clients **do not have a payment schedule recorded**.  

---

### 👤 Analyze Who Created the Client Records in 2025

Here, we look at the **CreatedBy** column to see which users created the client records.

---


```python
CreatedBy = Client_2025['CreatedBy']
counter = collections.Counter(CreatedBy)
print(counter)
print(len(CreatedBy))
```

    Counter({'ADMIN': 126, 'ANDROID': 27, 'WEBSITE': 4})
    157
    

---
### 🧾 Client Creation Source (2025)

- **126 clients** were created by **ADMIN** manually.  
- **27 clients** were added via **ANDROID** (mobile app).  
- **4 clients** were created through the **WEBSITE**.  
- In total, **157 clients** were recorded in 2025.

### 🧠 What This Tells Us

- The majority of client records were entered by **administrators**, indicating manual input dominates.  
- A smaller portion came from **mobile or web platforms**, which could reflect how clients register or how the system is used.  
- Understanding how clients are added can help **streamline processes**, **monitor sources of data entry**, and **ensure consistency in record-keeping**.
---
