# 📘 08: Distributed Systems-এ Unique ID Generator ডিজাইন

এই অধ্যায়ে আমাদের কাজ হলো একটি **distributed system-এ unique ID generator ডিজাইন করা**।

প্রথমে তোমার মাথায় আসতে পারে—
👉 “ডাটাবেসে `auto_increment` ব্যবহার করলেই তো হয়!”

![alt text](image-2.png)

কিন্তু সমস্যা হলো, distributed environment-এ এটা কাজ করে না।
কারণ:

- একটি single database server যথেষ্ট নয়
- একাধিক database-এর মধ্যে delay ছাড়া unique ID generate করা খুবই কঠিন

---

## 📌 Step 1: Problem বুঝা এবং Scope নির্ধারণ

System design interview-এ প্রথম কাজ হলো **clarification প্রশ্ন করা**।

চল একটা example দেখি 👇

---

### 🗣️ Candidate ↔ Interviewer Conversation

**Candidate:** Unique ID-এর কী কী বৈশিষ্ট্য লাগবে?
**Interviewer:** ID অবশ্যই unique এবং sortable হতে হবে।

**Candidate:** নতুন record এ ID কি সবসময় ১ করে বাড়বে?
**Interviewer:** না, ID সময় অনুযায়ী বাড়বে, কিন্তু সবসময় +1 হবে না। যেমন, সকালে তৈরি ID ছোট হবে, আর সন্ধ্যারটা বড় হবে।

**Candidate:** ID কি শুধুই সংখ্যা হবে?
**Interviewer:** হ্যাঁ।

**Candidate:** ID কত বড় হতে পারবে?
**Interviewer:** 64-bit এর মধ্যে থাকতে হবে।

**Candidate:** system-এর scale কেমন?
**Interviewer:** প্রতি সেকেন্ডে ১০,০০০ ID generate করতে পারতে হবে।

---

### 🎯 Final Requirements

উপরের আলোচনা থেকে আমরা requirement গুলো পাই:

- ✅ ID অবশ্যই unique
- ✅ ID শুধু numeric
- ✅ ID 64-bit এর মধ্যে
- ✅ সময় অনুযায়ী sortable
- ✅ প্রতি সেকেন্ডে ১০,০০০+ ID generate করতে হবে

---

## 🚀 Step 2: High-Level Design Options

Distributed system-এ unique ID generate করার জন্য কয়েকটা পদ্ধতি আছে:

1. Multi-master replication
2. UUID
3. Ticket server
4. Twitter Snowflake approach

এখন একে একে দেখি।

---

## 🔹 1. Multi-Master Replication

এখানে multiple database server ব্যবহার করা হয়।

👉 ID increment হয় k করে (k = server সংখ্যা)
এই অংশটা সহজভাবে বুঝি 👇

এই পদ্ধতিতে ডাটাবেসের `auto_increment` ফিচার ব্যবহার করা হয়, কিন্তু একটু ভিন্নভাবে। সাধারণভাবে ID ১ করে বাড়ে (১, ২, ৩…), কিন্তু এখানে তা করা হয় না।

👉 এখানে ID বাড়ানো হয় **k করে**, যেখানে
**k = মোট কতগুলো database server আছে**

ধরো, তোমার ২টা server আছে। তাহলে:

- Server 1 → 1, 3, 5, 7...
- Server 2 → 2, 4, 6, 8...

অর্থাৎ, প্রতিটি server নিজের আগের ID-এর সাথে **২ যোগ করে** (কারণ server সংখ্যা ২)।

---

### 👍 কেন এটা করা হয়?

এইভাবে করলে:

- একাধিক server একসাথে ID generate করতে পারে
- system কিছুটা scalable হয়

---

### 👎 কিন্তু সমস্যা কোথায়?

এই approach-এর কিছু বড় সমস্যা আছে:

- একাধিক data center থাকলে scale করা কঠিন
- সব server-এর ID সময় অনুযায়ী সাজানো থাকে না
- নতুন server যোগ বা বাদ দিলে পুরো system adjust করা ঝামেলাপূর্ণ
- multiple data center-এ scale করা কঠিন
- ID সময় অনুযায়ী sorted না
- server add/remove করলে সমস্যা

![alt text](image-3.png)

---

## 🔹 2. UUID (Universally Unique Identifier)

UUID হলো **128-bit unique number**।

👉 উদাহরণ:

```
09c93e62-50b4-468d-bf8a-c07e1040bfb2
```

![alt text](image-4.png)

👉 Wikipedia অনুযায়ী:

> প্রতি সেকেন্ডে ১ বিলিয়ন UUID ১০০ বছর ধরে generate করলেও duplicate হওয়ার সম্ভাবনা ৫০% [1]

### 👍 সুবিধা:

- generate করা সহজ
- কোনো coordination লাগে না
- highly scalable

### 👎 অসুবিধা:

- 128-bit (আমাদের দরকার 64-bit)
- numeric না
- সময় অনুযায়ী sort করা যায় না

---

## 🔹 3. Ticket Server

এখানে একটি **centralized server** ব্যবহার করা হয়, যা auto_increment দিয়ে ID দেয়। [2]
![alt text](image-5.png)

### 👍 সুবিধা:

- numeric ID
- সহজ implementation
- small/medium system-এর জন্য ভালো

### 👎 অসুবিধা:

- ❌ Single Point of Failure
- server down হলে পুরো system বন্ধ
- multiple server করলে sync সমস্যা

---

## 🔹 4. Twitter Snowflake Approach ⭐

আগের কোনো solution-ই সব requirement পূরণ করে না।

👉 তাই আমরা ব্যবহার করি **Snowflake approach** [3]
![alt text](image-6.png)

---

## 🧩 Snowflake ID Structure (64-bit)

একটি ID কে ভাগ করা হয়: [3]

| অংশ             | বিট |
| --------------- | --- |
| Sign bit        | 1   |
| Timestamp       | 41  |
| Datacenter ID   | 5   |
| Machine ID      | 5   |
| Sequence Number | 12  |

---

### 🔍 বিস্তারিত ব্যাখ্যা

#### 🔸 Sign Bit (1 bit)

সবসময় 0 থাকে (future use)

---

#### 🔸 Timestamp (41 bit)

- milliseconds since epoch
- default epoch: 1288834974657 (Nov 4, 2010)

👉 সময় বাড়লে ID-ও বাড়ে → sortable

---

#### 🔸 Datacenter ID (5 bit)

- 32টি data center support

---

#### 🔸 Machine ID (5 bit)

- প্রতি data center-এ 32 machine

---

#### 🔸 Sequence Number (12 bit)

- প্রতি millisecond-এ increment হয়
- max 4096 ID/ms/machine

---

## 🔬 Step 3: Deep Dive

### 🏢 Datacenter & Machine ID

- system start হওয়ার সময় set করা হয়
- পরে change করলে conflict হতে পারে

---

### 🕒 Timestamp Analysis

👉 41-bit max value:

```
2^41 - 1 = 2199023255551 ms
```

👉 ≈ ৬৯ বছর

অর্থাৎ:

- system ৬৯ বছর চলতে পারবে
- পরে নতুন epoch লাগবে

---

### 🔢 Sequence Number

- 12-bit → 4096 combination
- একই millisecond-এ multiple ID handle করে

---

![alt text](image-7.png)

## ⚠️ Step 4: গুরুত্বপূর্ণ বিষয়

### ⏰ Clock Synchronization

সব server-এর clock একই না হলে সমস্যা হবে [4]

👉 সমাধান: NTP (Network Time Protocol)

---

### ⚙️ Section Length Tuning

- low concurrency হলে timestamp বাড়ানো যায়
- high concurrency হলে sequence বাড়ানো যায়

---

### 🔁 High Availability

ID generator খুব critical system
👉 সবসময় available থাকতে হবে

---

## 🎯 Final Conclusion

আমরা চারটা approach দেখলাম:

| Method        | Result                  |
| ------------- | ----------------------- |
| Multi-master  | limited scalability     |
| UUID          | unordered, large        |
| Ticket server | single point of failure |
| Snowflake     | ✅ best solution        |

👉 Snowflake সব requirement পূরণ করে:

- scalable
- fast
- sortable
- distributed-friendly

---

## 🎉 শেষ কথা

Distributed system-এ unique ID generation একটা ছোট সমস্যা মনে হলেও,
👉 scale বাড়লে এটা বড় challenge হয়ে দাঁড়ায়।

Reference materials
[1] Universally unique identifier:
https://en.wikipedia.org/wiki/Universally_unique_identifier

[2] Ticket Servers: Distributed Unique Primary Keys on the Cheap:
https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/

[3] Announcing Snowflake:
https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake.html

[4] Network time protocol:
https://en.wikipedia.org/wiki/Network_Time_Protocol
