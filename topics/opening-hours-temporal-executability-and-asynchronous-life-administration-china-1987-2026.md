# From "taking leave to get things done" to "getting things done after work": opening hours, temporal executability and asynchronous life administration, China 1987–2026

## Research question

How many ways an ordinary person can live depends not only on whether a service exists, whether she qualifies and whether she can afford it, but also on a question often overlooked by technical and institutional history:

> **When this thing is open, do I have time?**

If banks, registration points, certificate counters, school confirmation points and work units all operate on the same weekday daytime, then a person who is already working, studying or carrying care duties having a right or an opportunity in theory does not mean she can execute it at no cost.

This note calls the problem **temporal executability**:

```text
formal eligibility
+ service exists
+ spatial access
+ technical access
+ temporal compatibility
→ life route is actually executable
```

The cost of "my disposable time does not overlap with the institution's opening hours, so I must take leave, skip class, swap shifts, ask someone else, queue early or give up" is called the **schedule-conflict tax**.

This differs from the repository's existing "scheduled information → ambient information". That work studies when information reaches a person; here we study: **when an institutional action allows a person to initiate it, when it truly enters the back office, and when it actually changes a real-world state.**

It also differs from "application portfolio / route multiplexing". A person may at the same time want to sit a postgraduate examination, look for work, take certificates, renew certificates and pay contributions; this note asks whether these routes can be fitted into the timetable of the same week without requiring her to leave her current school or job for each one.

Companion old-Web note:

- <https://github.com/tmzncty/old-web-archaeology/blob/main/docs/OPENING_HOURS_ASYNCHRONOUS_SUBMISSION_AND_BACKEND_PROCESSING_STATE_GAPS_1998_2015.md>

---

## I. Splitting states first: a 24-hour entry point is not a 24-hour completion

Any "apply online / 24-hour / never closes" material must be split at least into:

```text
service advertised
→ front-end reachable now
→ user can authenticate now
→ required materials are ready now
→ form/request can be submitted now
→ server has durably accepted it
→ payment/confirmation succeeds
→ request enters a queue
→ human or automated review occurs
→ result is generated
→ user encounters the result
→ real-world state changes
```

So we fix the following boundaries:

- `online ≠ 24-hour`;
- `24-hour submission ≠ 24-hour review`;
- `request submitted ≠ durable record`;
- `durable record ≠ accepted eligibility`;
- `reservation can be made anytime ≠ legal/physical act can occur anytime`;
- `24-hour self-service zone ≠ every service is available there`;
- `time-shifting ≠ time-saving`.

The last one matters especially. If an online application form still takes three hours to fill in, it may not have saved time; it may only have allowed those three hours to move from a weekday afternoon to the evening.

---

## II. Before the internet: what appears first is "machine time" and "inbox time"

### 1. ATM: detaching part of banking from the teller's timetable

IBM's institutional history of the ATM explains that the 2984 Cashpoint launched by Lloyds Bank and IBM in 1972 made 24×7 self-service banking a reality. It proves that **opening-hours decoupling** does not need the web, but the early machine carried only part of the banking state and cannot be read as "the bank as a whole works 24 hours from then on".

- **B/C (vendor institutional history, later compilation)**: IBM, *The ATM*.  
  <https://www.ibm.com/history/atm>

### 2. China 1987: no mass Internet does not mean no digital time decoupling

Bank of China material records that the first version of the Great Wall cash card was issued in Zhuhai in 1987 and put into ATM service; it also states clearly that because computer communication equipment was insufficient, a network covering the whole jurisdiction had not yet been realized, and use was limited to local savings offices in Zhuhai.

So here two errors must be rejected at the same time:

1. the period before 1994 cannot be written as "no digital communication / no electronic self-service at all";
2. nor can a local ATM network be written as ordinary households already having nationwide networked banking or Internet banking.

A more accurate sequence of stages is:

```text
bank counter only
→ local machine-assisted self service
→ regional interconnection
→ wider card network
→ Internet/mobile banking
```

- **B/C (Bank of China later institutional history)**: "China's First ATM Cash Card".  
  <https://www.bankofchina.com/aboutboc/ab5/200811/t20081119_11892.html>
- **B/C (Bank of China later institutional history)**: "Answering the Needs of Reform and Opening Up, Pioneering Chinese Credit Cards"; it records the 1992 regional ATM interconnection in Guangdong.  
  <https://www.bankofchina.com/aboutboc/ab7/200809/t20080926_6896.html>

### 3. Email: dismantling "both parties must appear at the same time"

ARPANET was not a mass network. The Computer History Museum records that in 1972 Ray Tomlinson wrote a network email program for ARPANET and established the `user@host` convention; this only proves a prehistory of asynchronous communication in research/institutional networks and cannot be extrapolated to ordinary households.

RFC 821 (1982) in turn preserves a key temporal semantics at the protocol level: if the user is not active at that moment, the mail may enter a mailbox, without requiring the recipient and sender to be present at the same moment.

- **B (computer history institution)**: Computer History Museum, Internet History, 1972.  
  <https://www.computerhistory.org/internethistory/1970s/>
- **A (original protocol)**: RFC 821, 1982.  
  <https://datatracker.ietf.org/doc/html/rfc821>

This shows that one important early capability of networks is not only "faster", but that **the two parties need not share the same time window**.

### 4. Minitel: mass non-counter-hour service predates the web

France's Minitel offers an overseas comparison closer to ordinary life. In 1987 *Le Monde* already described it as an everyday communication system with millions of terminals and thousands of services; in 1996, reviewing Banque Directe, the same paper described the 1994-launched service as counter-less and accessible 24 hours, and mentioned channels such as Minitel, voice servers, fax and PC.

- **A/B (contemporary media)**: Le Monde, 1987.  
  <https://www.lemonde.fr/archives/article/1987/04/15/les-nouveaux-tarifs-de-la-telematique-le-kiosque-multipaliers-a-l-etude_3543588_1819218.html>
- **A/B (contemporary media)**: Le Monde, 1996, *La banque à domicile a pris modestement son envol en France*.  
  <https://www.lemonde.fr/archives/article/1996/11/03/la-banque-a-domicile-a-pris-modestement-son-envol-en-france_3752975_1819218.html>

So "institutional service accessible at home, at non-counter hours" is not a historical stage unique to the World Wide Web.

---

## III. 1998–2004: from "machines never close" to "web pages can take the documents first"

A contemporary Sina picture report in 1999 described the Bank of China Merchants Bank off-site standalone self-service bank in Beijing providing 24-hour deposits, withdrawals, queries and transfers with 4 ATMs, 3 CDMs and 2 comprehensive information terminals. What really matters here is a template that recurs later:

```text
human counter closes
but
machine front-end remains open
```

- **B (contemporary media)**: Sina, 1999-08-31, "Pictures: 24-Hour Standalone Self-Service Banks Appear in the Capital".  
  <https://news.sina.com.cn/society/1999-8-31/10289.html>

The Internet then moved this "machine time" further into home and office computers, but the early web does not mean that all back-office work became synchronous and 24-hour.

So we introduce **front-end / back-end temporal split**:

- **front-end clock**: when the user can fill in, submit, query;
- **back-end clock**: when bank, work-unit, school or government staff review, settle, produce, issue.

Whenever one later sees "around the clock" or "online intake", one must ask: **which clock exactly became 24-hour?**

---

## IV. 2005–2012: an expansive future in which "the next route can also be squeezed into the evening"

### 1. 2008 Guangzhou economics qualification examination: 24-hour registration, but the whole route still crosses offline steps and waiting

A contemporary reproduction of the 2008 Guangzhou notice on the economics professional and technical qualification examination preserved a complete state chain. The registration system "accepted online registration 24 hours non-stop", but applicants still had to:

```text
fill in the form online
→ print the photo receipt
→ go to the designated photo studio
→ wait for the photo to be uploaded (up to 24 hours)
→ wait for the registration point's online confirmation
→ check the status
→ pay online
→ print the registration form
→ submit it to the work unit for review and stamping, and keep it for later certification
```

So it is a typical case of **time-shifting without full process decoupling**: a working person can fill in the form in the evening, but the photo, the work unit's stamp and the back-office confirmation still keep their own time boundaries.

- **B/A-near-primary (contemporary reproduction of an official notice)**: Guangzhou Personnel Examination Centre, Sui Ren Kao Zhong Xin Han [2008] No. 52.  
  <https://www.chinaacc.com/new/15/22/48/2008/4/lu113513204413480024876-0.htm>

### 2. Counter-example: the 2008–2009 postgraduate "online registration" was open only 9:00–22:00 each day

Contemporary Ministry of Education announcements state clearly: the postgraduate online registration system was open 9:00–22:00 each day, and afterwards one still had to appear in person on a designated date in November to confirm, pay and have a photograph taken.

So:

> **online ≠ 24-hour**

- **A (contemporary Ministry of Education announcement)**: 2007-09-10, 2008 master's registration.  
  <https://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/moe_1485/tnull_26364.html>
- **A (contemporary Ministry of Education announcement)**: 2008-09-17, 2009 master's registration.  
  <https://www.moe.gov.cn/moe_879/moe_329/moe_1798/tnull_39054.html>

### 3. 2008 civil service online registration: all-day submission also creates "staggering before dawn"

On the first day of national exam online registration in October 2008, a reporter actually operating the system met a "system busy" message and pages that did not respond for a long time; technical staff then advised applicants to stagger their access to the evening and early morning.

This adds **off-peak application labor**: a digital system in theory spares people from queuing physically, but when shared server capacity is insufficient people still move institutional business into the hours when others are asleep.

- **B (contemporary media, including on-site operation)**: Shenyang Jinbao / Sina, 2008-10-16.  
  <https://news.sina.com.cn/o/2008-10-16/032914580484s.shtml>

### 4. A contemporary 2008 job-seeker first-person account: submitting at any time does not mean marginal cost approaches zero

2008 campus recruitment material records that a graduate of South China University of Technology had submitted dozens of online applications since September without feedback, and called this state his own "online application phobia"; contemporary reporting also records that some companies' online application ran to more than ten pages and could take 3–4 hours.

This shows:

- the spatial cost of submitting falls;
- it can be completed outside office hours;
- but repeated form-filling, open questions and waiting for feedback create new time costs.

So we introduce **asynchronous clerical transfer**: part of the data entry and standardization labour previously borne by counters, HR or secretaries moves to the applicant's own evening.

- **B (contemporary media, first-person)**: Information Times / Sina, 2008-10-30.  
  <https://edu.sina.com.cn/l/2008-10-30/1406154992.shtml>
- **B (contemporary media)**: Changsha Evening News / Sina, 2008-11-06.  
  <https://edu.sina.com.cn/l/2008-11-06/1057155891.shtml>

### A new understanding of the expansive future

This stage is not only "more jobs/examinations can be seen online". The finer mechanism is:

> **a future route begins to be maintainable in the marginal hours of one's current life.**

People who study, intern or work during the day can register, check qualifications, send CVs and print materials in the evening, so that "the current route" and "the next route" can more easily run in parallel for a short while.

What this adds is **parallel-life temporal capacity**, but it is not free: the evening is also filled up with applications, exam preparation and status queries.

---

## V. 2015–2019: a congested future turns the "cost of taking leave" into an explicit institutional design problem

### 1. 2019 Beijing Dongcheng: a first-person account naming the schedule-conflict tax directly

When the People's Daily reported on Beijing Dongcheng's 7×24 government self-service zone in 2019, resident Li Yue said explicitly that previously going in person to do business was only possible during working hours, so she had to ask for leave from her work unit; with the self-service zone she could complete things after staff went off duty.

```text
paid-work hours
overlap
public-service hours
→ citizen sacrifices leave / work time
```

- **B (contemporary mainstream media, first-person)**: People's Daily, 2019-01-03, "Changes Seen in the Service Hall".  
  <https://legal.people.com.cn/n1/2019/0103/c42510-30500482.html>

### 2. 2019 Shanghai Xujiahui: a 24-hour front desk, but company changes still wait for back-office review

The 24-hour "single-network service" self-service point in the Xujiahui business district offers 434 items. Company staff can scan identity cards and paper materials to submit an application, but the report also states clearly that after submission one still has to wait for online review by the industry and commerce department, after which the change of business scope takes effect.

So:

> **front-end 24/7 ≠ final state 24/7**

A digital service may first hand the sovereignty over "when to submit materials" to the user, rather than keeping a whole organization doing manual approval in the small hours.

- **B (contemporary media)**: Jiefang Daily / People's Net, 2019-02-13.  
  <https://politics.people.com.cn/n1/2019/0213/c70731-30655103.html>

### 3. 2019 Wuhan: the commute home becomes a new time for doing business

In contemporary reporting on Wuhan's community 24-hour government terminals, resident Qiu Jiaoyu handled property registration information after finishing work at 6 p.m., saying explicitly that she could not normally take leave; another resident printed, on the way home from work, the property certificate needed for a child's school enrolment.

What appears here is **commute-administration folding**: a task that previously required taking half a day of separate leave is folded into the route home from work.

- **B (contemporary media, reprinted by a government site, first-person)**: Changjiang Daily / Wuhan Municipal Government, 2019-07-14.  
  <https://www.wuhan.gov.cn/zwgk/xxgk/zcjd/mtzj/202109/t20210928_1786556.shtml>
- **B (contemporary media, first-person)**: Wuhan Evening News / Sina, 2019-08-07.  
  <https://news.sina.com.cn/s/2019-08-07/doc-ihytcerm9018449.shtml>

### A new understanding of the congested future

When adults carry full-time work, documents, housing, children's schooling, social insurance and the next career plan at the same time, time itself is already a scarce resource. So institutions move from "everyone according to the institution's hours" toward "at least some matters at a time slot the person chooses".

This is not purely an efficiency improvement but a redistribution of **institutional time sovereignty**.

---

## VI. 2020–2022: a contingent future turns the asynchronous entry point from a convenience into continuity infrastructure

In 2020, when Wuhan's government service halls were not formally open, more than 97% of the city's government service items could be handled online. Contemporary reporting preserved a clear asynchronous case: on the evening of 14 March, a company submitted online an application for a food business licence for a new shop, and received the electronic licence the next morning.

The real state is not:

```text
night submission → instant approval
```

but:

```text
night submission
→ durable queue
→ next-day review/processing
→ electronic result
```

This is **asynchronous continuity**: when the physical hall closes, as long as an institution can still "take the documents first, process later", life courses and business activity may avoid coming to a complete standstill.

- **B (contemporary media)**: Changjiang Daily / China News Service, 2020-04-30.  
  <https://www.chinanews.com/sh/2020/04-30/9172164.shtml>

But digital continuity still depends on devices, networks, accounts, authentication, electronic materials, back-office systems and logistics, so it cannot be written as "the hall closing had no effect".

---

## VII. 2023–2026: a defensive future begins to demand "temporal fallback", not just one digital main road

### 1. 2025 Shanghai Qingpu: night windows prove that offline fallback still has value

In 2025 Shanghai Qingpu opened a "night session" for identity cards. In the contemporary official material, Mr Ni said that because daytime work was busy he had never managed to renew his card; Ms Xie, because her child's school hours conflicted with the window's hours, only managed to do it after the night session opened, after picking up her child from work.

This is not a story of "everything turned into an app". A mature system is more like:

```text
online route
+ self-service route
+ evening/weekend staffed route
+ daytime full-service route
```

- **A/B (contemporary local government material, first-person)**: Shanghai Qingpu District People's Government, 2025-05-15.  
  <https://www.shqp.gov.cn/shqp/sjtjzt/sjyw/20250521/1281525.html>

### 2. 2026 Beijing "never closes": different times are still different service modes

On 1 January 2026 the Beijing municipal government service centre began "never closes" service. The official explanation itself preserves the boundary: Saturday morning provides services by appointment; Saturday afternoon, Sunday and most public holidays mainly provide consultation, document intake and assisted handling; the 24-hour self-service zone provides specific terminals and document collection services.

So even "never closes" cannot be translated as "all items are handled by a human immediately, 7×24".

- **A/B (official information via CCTV/CNR)**: 2026-01-01.  
  <https://news.cnr.cn/native/gd/20260101/t20260101_527480035.shtml>

### A new mechanism of the defensive future: temporal fallback redundancy

An important matter should not have only one time entry point that completely conflicts with one's work, study or care.

If online identity authentication fails, one can go to the evening window; if the self-service machine does not support complex matters, there is still weekend document intake; if one cannot leave one's post during the day, there is at least another temporal route.

This **temporal fallback redundancy** does not pursue "all services handled by a human at three in the morning", but avoids one schedule conflict invalidating a whole life route.

---

## VIII. Reverse history: from "institutions do not wait for me" to "work can always find me"

Decoupling opening hours does not only have a liberating side.

The repository's existing remote-work topic points out that mobile communication and online work create **reachability capture**: work no longer requires the body to be in the office, which may also mean work messages enter evenings, weekends and travel.

So this topic must keep the reverse proposition:

```text
citizen/customer side:
service becomes available at more hours

worker side:
service may require someone/system to be available across more hours
```

Asynchronous queues, self-service machines and batch processing can partly separate the two; without such institutional design, "24-hour service" may merely transfer the schedule conflict from the person doing business to night-shift workers, customer service and back-office staff.

So future research on 24-hour infrastructure must also ask:

- during which hours does a machine work?
- during which hours must a person be on duty?
- does the back office process in batches the next day?
- who bears the night-shift labour?
- does the time freedom the user gains correspond to another group's time constraint?

---

## IX. Four "future times"

### 2005–2012: expansive future

Core mechanism: **squeezing the next route into the marginal time of the current life.** Registering at night, applying online, querying and staggering before dawn make the current route and the next route easier to run in parallel, but the night is also occupied by future projects.

### 2015–2019: congested future

Core mechanism: **reducing the number of times one has to step out of the working day for the administration of life.** "No need to take leave" becomes one of the most direct values of 24-hour service.

### 2020–2022: contingent future

Core mechanism: **take documents first, process later, maintaining institutional continuity.** The hall closing no longer means the queue stops, but continuity is transferred to accounts, platforms, back-office systems and electronic results.

### 2023–2026: defensive future

Core mechanism: **keeping fallback across several time slots and several channels.** The mature goal is not "everyone must go online", but avoiding a situation where things can be done only during the day, only in an app, only at a self-service machine, or only when one can take leave.

---

## X. Key matrix: which "ways of living" this changes

| Life domain | How the time interface constrains the route | What asynchronous/delayed service may change |
|---|---|---|
| Education | registration, confirmation and payment conflict with classes/work | allows study routes to be maintained at night, but on-site confirmation may still be synchronous |
| Employment | job fairs, online applications, qualification review | current job and next job can briefly run in parallel; online applications also swallow the evening |
| Housing | property title queries, documents, loan/housing-provident-fund matters | part of the business can be handled after work, reducing leave-taking |
| Marriage and family | marriage registration appointments, children's schooling, family members' documents | family matters more easily fold into the commute/evening |
| Migration | identity cards, passports, endorsements, certificates | migration and travel preparation need not always take up working days |
| Care | daytime care duties conflict with window hours | night/online entry points widen the executable time of carers |
| Informal labour | people without stable leave arrangements fear window conflicts more | services at non-working hours may be especially important |
| Long-term interruption | the unemployed have plenty of time but are still bound by institutional clocks | asynchronous systems do not only serve the "time-poor" |
| Documents and records | documents expire and registrations have deadlines | multi-slot entry points reduce the probability that one conflict breaks a route |
| Communication | synchronous telephone/on-site requirements need both parties reachable at once | mailboxes, messages and queues decouple the two parties' time |
| Internet platforms | the system itself has opening periods, load and deadlines | "online" forms an independent machine opening time |
| Information access | notices can be read at any time does not mean matters can be done at any time | the information layer achieves around-the-clock before the transaction layer |
| Social relations | instant messaging increases anytime reachability | time freedom may also reverse into an obligation to respond |
| Future expectations | the next plan consumes current life time | more futures can be maintained in the evening |
| Online/offline identity | night self-service relies on identity card, face, account | identity authentication becomes the precondition for opening at staff-less hours |
| Platform disappearance and memory | explanation pages are easily preserved, real night transactions are hard to preserve | later observers easily overestimate actual "24h" completion capability |

---

## XI. Evidence grades, counter-examples and hindsight risks

### Facts that can be stated with fair confidence

1. **B/C**: in 1987 China already had local ATM self-service, but equipment and networking capability were limited and cannot be extrapolated to the whole country or to Internet banking.
2. **A**: the mail semantics of RFC 821 (1982) already allowed a message to enter a mailbox when the recipient was not active.
3. **A/B**: in 2008 different Chinese online registration systems did not have uniform opening hours: there were 24-hour systems and also a national system open 9:00–22:00 each day.
4. **B**: on the first day of the 2008 national exam registration there was congestion, and technical staff advised staggering to the night/early morning.
5. **B + first-person**: in 2008 job-seekers already faced many online applications without feedback and a time burden of hours for a single form.
6. **B + first-person**: in 2019 many places' 24h government services explicitly took "no need to take leave, can do it after work" as their practical value.
7. **B**: in 2020 Wuhan an asynchronous processing chain of evening online submission and next-morning back-office completion can be observed.
8. **A/B + first-person**: in 2025 night identity-card windows still resolve real conflicts between working/school hours.
9. **A/B**: in 2026 the "never closes" government service centre still provides appointment, consultation/document intake and 24h self-service in layers by time; not all states are equivalent at every moment.

### Counter-examples

- Before the Internet appeared, ATMs, telephone banking, Minitel and email could already create time decoupling; so one cannot write "the web invented 24-hour service".
- Online registration may be open only 9:00–22:00 each day; so one cannot write "online = around the clock".
- A 24h form may still need manual review the next day; so one cannot write "all-day submission = instant completion".
- An online application may be longer than a paper form; so one cannot write "online = necessarily saves time".
- Night self-service cannot cover complex matters; so all-channel fallback cannot be simplified into an app replacing the window.
- Extending service hours may transfer the time cost to night-shift workers; so the user's time freedom does not mean a fall in total social time cost.

### Hindsight risks

- Do not project today's 7×24 app mentality onto the web of the 2000s; many websites then had fixed opening windows, manual review, delays in photo upload and on-site confirmation.
- Do not write "the registration window lasts a month" as "can be operated at any moment"; the daily opening hours, load and deadline rules must also be checked.
- Do not write "the user can submit at night" as "the institution has someone processing at night".
- Do not extrapolate one city's 24h terminals to the whole country.
- Do not extrapolate ARPANET's asynchronous mail to ordinary households.
- Do not write the local ATM pilot as ordinary people generally gaining time freedom.

---

## XII. Still undetermined

- The regional and population distribution of when ordinary Chinese households first widely felt that "financial matters can also be handled outside bank hours" in the 1990s still lacks better contemporary user material.
- Whether the real daily opening hours of early online banking, registration and government websites in 1998–2005 were stable still needs more historical help pages or captures.
- The DOM, charset, session, server clock and overload state of the original 2008 Guangzhou examination registration page were not verified against a WARC/Wayback capture in this round.
- Across occupations, how much working time "taking half a day of leave for one document/bank/housing matter" actually takes lacks comparable quantitative series.
- How much night-shift labour 24-hour user entry points transfer to customer service, operations and review staff needs labour-history material to answer.
- Whether "can do it after work" matters more to workers without stable labour contracts and unable to take leave freely than to white-collar workers: current material still leans toward urban formal employees.
- The national distribution of 2015–2019 and 2023–2026 still cannot be replaced by a few model city cases.

---

## XIII. Hypotheses that can be further tested

### Hypothesis A: what the Internet expanded first is not necessarily the total number of services but "institutional business can be scheduled into more slots of the day"

Method of testing: compare the daily opening hours, mandatory in-person steps and back-office processing delay of the same transaction across three periods: paper/counter, early web, mobile.

### Hypothesis B: time decoupling raises the capacity to "prepare the next route without leaving the current route"

Objects of testing: taking certificates while employed, sitting postgraduate examinations while employed, job searching while working, applying from another place.

But causality cannot be inferred from the mere launch of a registration website; a contemporary first-person account of "what would happen if it could only be done on site on working days" is needed.

### Hypothesis C: mature digital institutions are not fully real-time but better at queuing safely

```text
03:00 user can submit
→ request is durably timestamped
→ queue survives overnight
→ 09:00 backend continues
→ user can later inspect status
```

This is more worth studying as a historical mechanism than the slogan "never closes".

---

## XIV. What this round changed in our understanding

In the past we often asked:

> does a person qualify to sit the examination, get the document, apply, migrate?

Now we must also ask:

> **on which day, at what hour must she appear? Do those hours already belong to school, an employer, a child, an old person or the commute?**

So an ordinary person's menu of futures has not only eligibility boundaries but also **time boundaries**.

From ATMs, mailboxes, Minitel and early registration websites to 24-hour government terminals and night windows, the long-term change is not simply "society is getting faster" but:

> **more and more institutional actions no longer require the ordinary person's body, the institution's staff and the information system to appear in the same hour at the same time.**

This adds a very concrete freedom: one need not first take half a day off from one's current life in order to maintain the next life route.

But it also creates a new risk: the night is continually occupied by applications, forms, messages and work. So what is truly worth tracking is not "online around the clock" but **who gained the power to move a task to another time slot, and who thereby lost the hour in which they could really switch off.**
