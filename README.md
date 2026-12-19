# Beyond the Dunes

**Tatweer Hackathon Edition 2 · Track 2 · Community · Al Dhafra**

[Open the live planner](https://monkeydeboody.github.io/beyond-the-dunes/) · [Watch the one-minute demo](https://monkeydeboody.github.io/beyond-the-dunes/demo.html) · [Read the local correspondence](./Beyond_the_Dunes_Partnership_Evidence.pdf)

A visitor has time for one stop before an outing in Liwa. What could they see, and which local producer could they find again once they get home?

Beyond the Dunes puts both answers on the same list. Visitors can keep the place, its story and the business link together without creating an account.

## Try it in under a minute

1. Open the [planner](https://monkeydeboody.github.io/beyond-the-dunes/#planner). Choose **Liwa Oasis** and **Food & agriculture**.
2. Press **Suggest one stop**. Alternatively, choose **A short discovery · 1 place** and **Create my journey**.
3. Look for **Liwa Oasis** and **Liwa Dates**. The oasis entry explains the landscape and the producer entry links to a local business.
4. Choose **Save all discoveries**, then **View saved list**. Reload the page. Open **Saved** and use **Open listing information** under Liwa Dates.
5. Choose **Export my list**. The text file keeps the links, including a map search for the heritage stop, for a later visit.

Try **Dalma Island** and **Maritime heritage** next. **Suggest one stop** returns Delma Museum and Muharat Delma Restaurant. The first pair stays saved unless you remove it.

## What we built and why

Al Dhafra attracts visitors for events such as the Liwa Festival. A producer can lose the opportunity to be found again if a visitor only saves the name of an attraction. Our site is for visitors, UAE residents planning a day out, and local businesses and community initiatives that want to be discovered.

The site includes eight cultural destinations and five business or community listings. Visitors can open it from a QR code or a direct link, filter heritage cards, explore an area on a map, build a shortlist and save or export it. Area filters narrow the heritage choices. Interest tags rank them, and the planner chooses a related listing using area and interest. It labels regional suggestions when they fall outside the selected area.

[Experience Abu Dhabi](https://visitabudhabi.ae/en/where-to-go/regions/al-dhafra) already helps visitors explore Al Dhafra. [Google Maps](https://support.google.com/maps/answer/3184808?hl=en) already lets users save places. Our contribution is the pairing. Someone starting with date farming in Liwa can discover the landscape and a producer together, then keep both links in one action. The visitor does not need to know which business to search for first.

## What we learned from two guided phone tests

Two people explored the site on their phones while our team spoke with them. We summarise the discussions here without identifying either person. Times refer to the original field recording.

| Observation | What we did |
| --- | --- |
| Visitor 1 asked what the area option “inspiration” meant (1:42–1:49). | We renamed it **All areas in Al Dhafra** so the scope is explicit. |
| The same visitor described finding shopping and heritage options that matched his interests (3:27–3:46). | We kept the place and business together and included a direct **View saved list** link in the result. |
| Visitor 2 wanted a stop before an outing he had already planned (5:53–6:00). | We added **Suggest one stop**. It uses the current area and interest, even if the visitor had selected several stops. |

During development, we also replaced illustrated destination cards with photographs following feedback. See the [15 December change](https://github.com/monkeydeboody/beyond-the-dunes/commit/59929103ee05bb056502be1f591c751721a26e3c) and the photo cards from 0:24 in the [demo](https://monkeydeboody.github.io/beyond-the-dunes/demo.html). The walkthrough uses captures of the updated website. Look for **Suggest one stop** at 0:13 and **View saved list** at 0:47.

These observations describe guided use. We have yet to measure how often visitors return to a saved listing or make a purchase.

**Survey correction.** An earlier 148-entry survey export included 133 identifiers matching our synthetic test data. We withdraw the aggregate counts and percentages shown in earlier materials. We have excluded the entire export from our user evidence. The observations above come from the two recorded sessions.

## Local involvement

The [evidence register](./Beyond_the_Dunes_Partnership_Evidence.pdf) distinguishes written replies, permissions and contact records.

- **Liwa Dates, page 3.** The company permitted us to mention it and invited further contact.
- **Al Dhafra Honey, page 6.** The business gave website feedback and permission to be listed.
- **Siaa, page 8.** The initiative expressed interest and asked to be included.
- **Pages 9–10.** These record a messaging exchange attributed by our team to Western Souk & Mall and phone outreach. A call log alone cannot establish what was agreed.

These contacts helped us decide what to include. We make no claim of sponsorship or formal agreements with all five organisations.

## How a pilot could run

Our proposed pilot starts with one approved QR display. The student team would check official links and opening information monthly, ask businesses to verify changes and remove outdated listings. The current static site can run on [GitHub Pages for a public repository](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages). We estimate **AED 0 in additional monthly hosting fees** on the free plan. Printing, permission to display the poster and volunteer time would be separate.

We would first measure whether adult volunteers can save a pair and reopen the correct business link without help. A later pilot could ask participating producers about referrals. A saved link alone cannot establish a visit, purchase or income.

## Changes since Milestone 3

- Clarified the area selector and added a shortcut for visitors with time for one stop.
- Added destination photos inside the plan, a link to Saved and map searches in exported lists.
- Clarified the scope of local organisations’ involvement and corrected the survey evidence.
- Added the short demo, test instructions and a proposed pilot plan.

## Technical notes

The site uses HTML, CSS and JavaScript in `index.html` with photographs in the `images/` folder. For local use, clone the repository, run `python3 -m http.server 8000` in the root and open `http://localhost:8000/`. No build step or account is needed.

Saved lists use storage in the current browser. Clearing site data or ending a private session can erase them. External maps and listing links require internet access. Map searches do not confirm directions, opening hours, access rights or bookings. The optional anonymous feedback form is for adults aged 18 or older. The planner works without completing it.
