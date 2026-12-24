# From "please read it aloud to me" to completing digital transactions oneself: visual impairment, assistive technology and interface executability (China, 1953–2026)

> Research question: whether a visually impaired person can study, work, shop, do banking and use public services cannot be answered by whether those services exist; one must also ask whether information can be perceived, whether controls can be operated, whether authentication can be completed independently, and whether the whole task chain can be carried to the end without handing over passwords, privacy and the power to decide to another person.

Status: research note / cross-repo life-history study  
Last research pass: 2026-09-05  
Companion old-Web note: `tmzncty/old-web-archaeology/docs/SCREEN_READER_WEB_ACCESSIBILITY_SEMANTIC_NAVIGATION_AUTHENTICATION_AND_TASK_COMPLETION_STATE_GAPS_1999_2015.md`

## 0. A new variable: interface executability

This repository has already studied telephones, pagers, email, broadband, online banking, education platforms, shopping, job search and digital identity, but it often assumes an unstated default user: once the network is reachable and the account is valid, the user can see the page and complete it.

For visually impaired people this default does not hold:

```text
network/terminal usable
≠ assistive technology usable
≠ page content can enter assistive technology
≠ structure understandable
≠ controls operable
≠ login/captcha completable
≠ payment or submission result confirmable
≠ whole task independently completable
```

Hence **interface executability** is needed: whether a specific person can go from finding the entry point all the way to the final real-world state.

**Proxy dependence** is also needed. If one must ask family, classmates, neighbours or staff to read material aloud, enter a password, drag a captcha or confirm a transaction, then although the service exists, the individual still hands over part of their privacy, time autonomy and decision power to another person. Proxy help matters, but `information exists ≠ independent task completion`.

## 1. Before the Internet: turning content into another format first

The 2019 institutional history from the China Braille Press traces the prehistory back to a 1953 braille compilation/publication organisation, with the *Monthly for the Blind* starting publication in 1954. This is a later retrospective institutional history and does not pretend to be evidence contemporaneous with the 1950s.

Source (C/B, later institutional history):  
https://pac.org.cn/hangyedongtai/3606.html

It suffices to restore a pre-internet baseline: between ordinary printed text and content that a visually impaired person can actually read there must be a conversion chain of braille, radio, recordings, audio materials, special schools/libraries or human reading aloud. This can be called **format-mediated access**.

That means:

```text
a book has been published
+ it can be bought in a bookshop
≠ the person has a readable version
```

The Internet did not begin from "there was no information"; rather, it gradually shortened the waiting and proxy labour of this additional format conversion.

## 2. Foreign prehistory: Deafnet in 1978 shows that disability-related digital communication also predates the mass Internet

An institutional history kept by SRI today records that in 1978 the US HEW funded Deafnet, first building a demonstration system at Gallaudet University; the mail software was modified from ARPANET email, by 1979 it had expanded to the mail hosts of Boston and SRI, and later deployment was attempted in nine metropolitan areas. SRI itself acknowledges that later spread was less successful than the demonstration stage.

Source (C/B+, institutional retrospective):  
https://www.sri.com/hoi/deafnet/

So the correct conclusion is not "in 1978 Americans who were deaf were already widely online", but that experiments in disability-related digital communication could be built on early network technology before the mass household Internet. Adoption must still be divided into: the experiment exists, an institution can use it, a small number of individuals can use it sustainably, ordinary people can reach it, large-scale everyday integration.

This also reminds us that Chinese prehistory cannot be written as "there was no network at all before 1994", and even less can research/mail/leased lines be written as ordinary households already living on the Internet.

## 3. 1997–2000: the human-reader bottleneck and the screen-reader turning point

A 2007 Yangcheng Evening News article preserves Wang Yongde's contemporaneous first-person life history. After going blind he had mainly taught himself through radio; in 1997 he borrowed money to buy a computer costing more than 10,000 yuan. Programming books had no braille edition, so he asked relatives, friends and neighbours to read them aloud and record them on tape, then listened repeatedly.

Source (B+, contemporaneous interview/report):  
https://news.sina.com.cn/c/2007-06-08/170211985722s.shtml

This displays the **human-reader bottleneck**: the computer has been bought and the technical book has been published, yet it still does not follow that the person can read the book independently.

The report records that he made the first version of his screen-reading software at the end of 1999, registered it in 2000, and continued to upgrade it afterwards. The report calls it "the first in the country"; this topic does not upgrade that priority claim into a nationally verified conclusion about software history.

What really matters is that the conversion point moved:

```text
paper book → another person reads aloud → tape → the person listens
```

gradually became:

```text
digital text → screen-reading software → the person listens and operates in real time
```

Format conversion moved, in part, from "another person's schedule" into the user's own terminal.

## 4. 2005–2012, the expansive future: from reading information to opening a route through life

The same 2007 report records that screen-reader users were already using the internet for chatting, search and receiving distance education; one interviewee who obtained a relevant diploma through distance education said that the internet widened an originally narrow range of information and social contact, and brought more employment possibilities.

This cannot be extrapolated to say that visually impaired people generally obtained higher-education opportunities, but it proves that a real new route had appeared:

```text
not entering an ordinary campus
+ screen-reader access to digital courses/online information
+ maintaining distance-learning relationships
→ some educational routes begin to be executable
```

Assistive technology is therefore not an "add-on feature" but a bridge that converts general digital infrastructure into educational, social and occupational infrastructure.

## 5. 2008: responsibility expands from "the user must have tools" to "websites must also cooperate"

Before the 2008 Beijing Olympic and Paralympic Games, the Internet Society of China and others launched an information-accessibility website initiative. A contemporaneous notice on 1 April explicitly proposed relevant standards and pushed the Organising Committee, the China Disabled Persons' Federation and some government/portal websites to carry out accessibility retrofits.

Source (A/B+, contemporaneous association notice):  
https://www.isc.org.cn/article/1521.html

In October of the same year Guangming Daily reported on the spot that the China Braille Digital Library had opened, with blind readers using screen readers, keyboards and voice prompts to enter the website and use e-books, audio, video and online lectures.

Source (B+, contemporaneous newspaper report):  
https://www.gmw.cn/01gmrb/2008-10/15/content_848568.htm

Two important distinctions appear here.

First, **accessibility is a stack**: screen-reading capability, browser/user agent, page structure, semantics, keyboard operation and authentication must all connect.

Second, **special-purpose accessible space ≠ mainstream Web accessibility**. A dedicated braille digital library can work very well without proving that the recruitment, online banking, shopping and registration pages of the same year worked equally well.

Internationally, the W3C had already published WCAG 1.0 on 1999-05-05, explicitly discussing text alternatives, navigation, different user agents and assistive technologies.

Source (A, original standard):  
https://www.w3.org/TR/WCAG10/

The national standards information public service platform records that YD/T 1761-2012 was published on 2012-12-28, took effect on 2013-03-01, and replaced YD/T 1761-2008.

Source (A/B+, standards registry):  
https://hbba.sacinfo.org.cn/stdDetail/ccac3842174d800dd0165ba4d77c638b

The history of standards reminds us: `a page can render ≠ information can be perceived ≠ controls can be operated ≠ the flow can be understood ≠ reliable compatibility with assistive technology`.

## 6. 2009–2010: interface compatibility begins to widen the set of imaginable occupations

In 2010 China Youth Daily reported that a group of visually impaired university students, after difficulties in job hunting, opened a Taobao shop, hoping to turn it into a practical training base for visually impaired people and compiling a "blind-use operation guide for Taobao" and an electronic handbook. The report also preserves a diary fragment by team leader Shen Chenxian dated 2009-07-06; the team said explicitly that it did not want massage to be the only occupational route, and had also imagined telephone marketing, English translation, psychological counselling and other work centred on text, language and computers.

Source (B+, contemporaneous report with contemporaneous diary excerpt):  
https://news.sohu.com/20100221/n270322328.shtml

This adds **route expansion through interface compatibility**.

But counter-examples must be kept: knowing how to use a screen reader does not mean the whole Taobao chain of transactions, customer service, payment and refunds is accessible; one successful shop does not mean overall employment barriers have disappeared. `accessible task route ≠ structural equality`.

## 7. 2015–2019, the congested future: mobile internet widens independent life and can also recreate dependence

In 2019 China Youth Daily interviewed the visually impaired piano tuner Chen Yan. She relied heavily on online shopping; the report preserves her memories of dependence and awkwardness in physical shopping, and explains how a phone's screen reader turns an interface into speech.

Source (B+, contemporaneous first-person report):  
https://it.people.com.cn/GB/n1/2019/1203/c1009-31486466.html

From 1997 to 2019 a change at the task level can be seen:

```text
1997: ask someone to read a technical book onto tape
2019: screen reader enters general e-commerce; search and buy by oneself
```

But this is not linear progress. Web → App, complex scripts, pop-ups, graphical captchas, touch-screen widgets and platform redesigns can all break a route that worked yesterday. This topic calls it **accessibility regression**.

Hence: `newer interface ≠ more accessible interface`.

## 8. 2020–2022, the contingent future: accessibility becomes continuity infrastructure for services

On 2020-12-25 the Ministry of Industry and Information Technology issued the "Special Action Plan for Age-Friendly and Accessibility Transformation of Internet Applications", deciding to run a one-year special action from January 2021, explicitly addressing the difficulties older people and people with disabilities face when using websites, Apps and other intelligent technologies.

Source (A, MIIT policy):  
https://www.miit.gov.cn/jgsj/xgj/wjfb/art/2020/art_18a8b1029f724afc8b31264fcd0f4106.html

This cannot prove that after the retrofit all applications were truly usable. It shows that as shopping, finance, health care, education and public services become increasingly digital, being unable to use digital entry points is no longer only an experience problem but becomes a **continuity risk**.

Especially when the offline fallback is temporarily closed, throttled or slowed:

```text
digital entry point unusable
+ offline backup route restricted
→ the whole task may become non-executable
```

So this stage needs **accessibility as continuity infrastructure**.

## 9. 2023–2026, the defensive future: the point is not whether there is an "accessibility button" but that key steps must not shut people out again

The Law on the Building of an Accessible Environment was adopted on 2023-06-28 and came into force on 2023-09-01. Article 32 requires websites, service platforms and mobile internet applications built with fiscal funds to progressively comply with the relevant accessibility standards, and encourages the fields of news, social networking, shopping, health care, finance, education and transport to comply progressively; Article 39 further requires public services involving health care, social insurance, finance and payment of living expenses to retain on-site guidance, manual handling and other traditional methods.

Source (A, law):  
https://gxca.miit.gov.cn/zwgk/zcwj/flfg/art/2024/art_340a68cb6a8e45ae81c121630dd37346.html

A mature route is therefore not "everyone uses a single App", but:

> **accessible primary route + usable fallback route.**

A 2024 People's Daily article preserves specific sticking points: Shang Lei could not complete a slider puzzle captcha using a screen reader; Wang Yang said he could use a screen reader for most mobile banking business, but some bank Apps are incompatible with screen readers, and some scrambled password keyboards even disable the screen reader, so that he cannot enter his password independently; He Chuan mentioned that close buttons hidden in splash-screen advertisements also cause operational obstacles.

Source (B+, contemporaneous first-person reporting):  
https://cpc.people.com.cn/n1/2024/0429/c64387-40226186.html

This adds **security–accessibility collision**: security designs such as captchas, anti-shoulder-surfing keyboards and face recognition, if there is no accessible alternative route, may block legitimate users at the same time.

So an evaluation of security must also ask: `can a legitimate user complete authentication independently?`

## 10. 2025: accessibility upgrades also carry migration costs

In May 2025 a new version of the China Braille Digital Library went online. Guangming Daily reported that the new version was designed according to WCAG 2.1, strengthening full-keyboard operation, shortcut commands and non-visual information channels, with the goal of accessibility through the whole flow from retrieval to content acquisition.

Source (B+, contemporaneous report):  
https://society.people.com.cn/n1/2025/0530/c1008-40490809.html

In another contemporaneous report in June, a low-vision reader, Du Chunlei, tried the new website with staff help, while saying explicitly that he was not yet familiar with the new version.

Source (B+, contemporaneous first-person report):  
https://paper.people.com.cn/rmrbhwb/pad/content/202506/16/content_30079370.html

Hence `standards conformance ≠ zero learning cost`. New navigation, shortcut keys, authentication and search structures can all create **accessibility migration cost**.

## 11. Comparing four kinds of future

| Period | Typical mechanism | Contemporaneous grammar |
|---|---|---|
| 2005–2012, expansive | screen readers, distance education, digital libraries, online shops, website standards | "This route basically did not exist before; now perhaps it can be tried." |
| 2015–2019, congested | phones bring more transactions to hand, but every platform has its own compatibility obstacles | "The internet makes me more independent, but I have to maintain many interfaces." |
| 2020–2022, contingent | the offline alternative route may suddenly be restricted, and online accessibility becomes a condition of continuity | "If online is the only realistic route, can I still complete it?" |
| 2023–2026, defensive | security verification, redesigns and App black boxes may close routes again; the law also stresses digital accessibility and traditional fallback | "The primary route must work, and when it breaks there must still be a backup route." |

## 12. How the emphasis matrix changes

- **Education**: the existence of a course and the executability of the learning interface must be separated; braille/radio/recordings → screen readers → distance education.
- **Employment**: an operable general-purpose computer widens the set of occupations, but recruitment, office software and authentication can still close routes.
- **Independent living**: whether shopping, banking and bill payment can be completed independently changes how much proxy labour is needed after leaving the family home.
- **Migration**: buying tickets, navigation, communication and remote services can reduce the need for proxies in an unfamiliar city, but every interface may bring new obstacles.
- **Informal work**: online shops and remote text work are new routes, yet depend on payment, customer service, logistics and platform compatibility.
- **Long-term interruption**: blindness/low vision should not be automatically coded as a permanent interruption of a life; assistive technology may reopen educational and occupational routes.
- **Identity documents and records**: captchas, password keyboards and identity verification determine whether a person can access digital records themselves.
- **Communication**: human reading aloud/radio/braille → screen reader + Web/App; information conversion gradually moves from a special format into general infrastructure.
- **Internet platforms**: a readable page and a completable task must be separated; an update may cause accessibility regression.
- **Social relationships**: the network widens the discovery of peers and can also reduce information exchanges that had to be mediated by relatives and friends.
- **Expectations of the future**: "I can't do this occupation" sometimes becomes "if the interface works, I can try".
- **Online/offline identity**: independent authentication is part of digital autonomy.
- **Historical preservation**: archives often keep the visual DOM but do not keep the accessibility tree of the time, the focus order, the screen-reader output and the actual completion of tasks.

## 13. Counter-examples and hindsight risk

1. **Do not write the 1990s as "visually impaired people had no information"**: braille, radio, recordings, schools, libraries and human reading aloud had long constituted infrastructure.
2. **Do not treat highly skilled cases such as Wang Yongde as a general sample**: his borrowing to buy a computer, self-taught programming and entrepreneurial career are highly selective.
3. **Do not jump from "can read the page" to "can get things done"**: shopping, banking, registration and job applications all involve chains of authentication, submission, payment and feedback.
4. **Do not extrapolate dedicated braille websites to mainstream Web accessibility**.
5. **Do not treat the publication date of a standard or law as the day reality changes immediately**.
6. **Do not extrapolate the experience of visual impairment to all types of disability**: hearing impairment, physical impairment and cognitive impairment need different interface models.
7. **Do not write a one-way history of technological progress**: a real route may be `open → closed after redesign → workaround → opened again`.

## 14. Not yet established

Still missing:

- more contemporaneous first-person accounts from the 1980s–1990s of the costs blind people faced for braille books, recorded teaching materials, public libraries and family members reading aloud;
- the prices of computers, sound cards and screen-reading software for ordinary visually impaired users in 1997–2002 and their share of income;
- the actual usage distribution of different Chinese screen-reading software in the 2000s;
- the usability of mainstream recruitment, online banking, education and e-commerce websites in 2005–2010 on specific browser/screen-reader combinations;
- a verifiable version chain showing "the same task went from completable to uncompletable before and after a certain website's redesign";
- continuous forum or blog material from ordinary users in 2018–2019 about App updates causing obstacles/fixes;
- fine-grained first-person ledgers for health care, procurement, finance and education in 2020–2022, when online became the main realistic route;
- whether the manual fallback of each public service in 2023–2026 is realistically reachable, and not merely present in institutional texts.

## 15. Concepts added in this round

- `interface executability`
- `proxy dependence`
- `format-mediated access`
- `human-reader bottleneck`
- `assistive-stack executability`
- `special-purpose access / mainstream-access gap`
- `route expansion through interface compatibility`
- `accessibility regression`
- `accessibility as continuity infrastructure`
- `security–accessibility collision`
- `accessible primary route + usable fallback route`
- `accessibility migration cost`

## 16. What this changes in our understanding of "how people lived"

One cannot say only that the Internet gave ordinary people more information, work, education and services. Only when the interface can be perceived, understood and operated by this specific person, and can complete authentication, submission and feedback, does that "more" truly belong to her.

> **The life freedom an era gives an ordinary person depends not only on how many schools, jobs, banks, shops, websites and Apps exist in society, but also on whether she can get that thing done with her own hands without handing her passwords, privacy, time and decision power to another person.**
