# Data centers: what local governments decide, and what the evidence shows

Report. SAFE Research Institute, Science and Freedom for Everyone Foundation.
Published December 14, 2026. Version 1.0.
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
Page: https://saferi.org/library/data-centers-local-decisions
PDF: https://saferi.org/library/pdf/data-centers-local-decisions.pdf

> A data center application asks a county or city to decide about land, noise, water and local taxes, while the largest cost question, who pays for new power supply, is settled by state utility regulators.

## Key findings

1. **Data centers used an estimated 192 terawatt-hours of electricity in 2024, 4.7 percent of United States consumption, and the national laboratory that makes the estimate projects 649 terawatt-hours in 2030, with a published range of 521 to 843.** No government agency measures data center electricity use directly; the figures are models. (Figure 1)
2. **Growth is concentrated.** Electricity sales to businesses (commercial plus industrial) rose 8 percent nationally from 2019 to 2025, but 40 percent in Virginia, 35 percent in Oregon and 33 percent in Texas, and fell in 24 states and the District of Columbia, California among them. Not all of that growth is data centers. (Figure 2, Table A1)
3. **Through 2025, utilities whose business load grew fastest did not show larger residential price increases than other utilities.** Among 933 utilities, the median residential price rose 19 percent in the fastest-growing quarter and 20 percent in the slowest. That is the record so far. It does not settle what happens next: the market monitor for PJM Interconnection, the grid operator for 13 states and the District of Columbia, attributes $29.4 billion in capacity costs over four auctions to data center load, and those costs reach bills from 2025 through 2029. (Figures 4 and 5)
4. **Sales tax exemptions for data center equipment return less in state revenue than they cost, by the states' own audits, while local governments can collect large property tax revenue and few permanent jobs.** Virginia's auditor estimates 22 cents of state revenue per dollar exempted. In Loudoun County, Virginia, data centers supplied 31 percent of local tax revenue in fiscal year 2023. A typical 250,000-square-foot building has about 50 full-time workers, and about 1,500 on site at the peak of construction. (Figures 6 and 7, Table 3)
5. **Water use is mostly undisclosed.** No federal series counts it. Virginia's auditor found most data center buildings use no more water than a large office building, while 11 buildings each used more than 50 million gallons in 2023. (Section 4)
6. **Thirty-three local measures on data centers were adopted on November 3, 2026, in eight states.** Thirteen prohibit data centers above a size threshold, most often 25 megawatts, and seven impose a temporary pause. (Table 5)

## Summary

When a company applies to build a data center, the county or city decides whether the land may be used that way and on what conditions. It does not decide what the facility pays for electricity or who pays for the power plants and lines built to serve it. State utility commissions decide that, and state legislatures decide whether the equipment inside is exempt from sales tax.

This report sets out what each level of government decides and what public data shows about electricity, water, taxes, jobs and noise. It gives the evidence that supports the case for data centers and the evidence that supports the case against, and says where the data runs out. It takes no position on any project, ordinance or bill.

## 1. Who decides what

A single project passes through at least four decision-makers. They answer different questions, and an answer from one does not bind the others.

**Table 1. Who decides what**

| Decision | Who decides | What they can and cannot settle |
| --- | --- | --- |
| Whether the land may be used for a data center, and on what conditions | County board, city council or planning commission, through zoning, a special or conditional use permit, or a development agreement | Location, setbacks, height, noise limits, screening, hours for generator testing, studies required with the application. Cannot set electricity rates |
| Local property tax treatment | County or city, within state law | Tax rate on computer equipment, depreciation schedule, abatements where state law allows them |
| State sales tax exemption on servers and equipment | State legislature | Whether an exemption exists, its investment and job thresholds, when it expires |
| Electricity rates, minimum bills, contract terms, who pays for new lines and generation | State utility commission (or the governing board of a public power utility or cooperative) | Rate classes, large-load tariffs, cost allocation between customer classes |
| Air permits for backup generators | State or regional air agency, under federal engine rules | Engine standards, hours of non-emergency operation, reporting |
| Water supply | Local water utility or district; state for withdrawals | Whether supply is available, at what price, with what conditions |

The practical consequence for a planning commission: a zoning approval is the one decision in the chain that the local body fully controls, and it is usually made before the utility commission has decided how the power costs will be shared.

## 2. Electricity

### How much, and how sure

Lawrence Berkeley National Laboratory publishes the estimates most agencies use. Its 2025 update puts data center electricity use at 192 terawatt-hours in 2024, 4.7 percent of national consumption, up from about 60 terawatt-hours a year in 2014 to 2016 and 76 in 2018 [1, 2]. Its reference projection is 464 terawatt-hours in 2028 and 649 in 2030, with a 2030 range of 521 to 843 [1].

![Figure 1](assets/data-centers-local-decisions/fig1_us_data_center_electricity.png)
*Figure 1. United States data center electricity use, estimates and projections. Values through 2023 and the 2028 range come from the 2024 report; the 2025 update revised earlier years slightly downward without printing new figures. Source: [1, 2]. Data: `assets/data-centers-local-decisions/fig1_us_data_center_electricity.csv`.*

These are modeled figures built up from shipments of servers and assumptions about how hard they run. The laboratory notes that very few companies report actual electricity use [2]. The United States Energy Information Administration (EIA) does not publish a data center series; it says data center use is represented only inside total commercial-sector consumption [3]. In March 2026 it began voluntary pilot surveys of data centers in Texas, Washington state and Northern Virginia, and told a senator the results "will not be official government statistics" [4, 5].

### Where the growth is

Because no agency counts data center load by state, the closest public measure is electricity sold to business customers, which every utility reports to EIA each year in two classes, commercial and industrial. The Institute computed the change from 2019 to 2025 for every state from the detailed utility filings (Methods). The two classes are added together here because utilities do not sort data centers consistently: a utility may report a large data center as commercial one year and industrial the next.

![Figure 2](assets/data-centers-local-decisions/fig2_state_business_sales_change.png)
*Figure 2. Change in commercial plus industrial electricity sales, 2019 to 2025. Source: EIA Form EIA-861 [6]; Institute calculation. All 50 states and the District of Columbia are in `assets/data-centers-local-decisions/fig2_state_business_sales_change.csv` and Table A1.*

Nationally, business sales rose 8.0 percent (190 terawatt-hours) and residential sales 5.5 percent. Texas added 89 terawatt-hours and Virginia 28.5, far more than any other state. Fifteen states grew faster than the national rate. Business sales fell in 24 states and the District of Columbia. California's fell 3 percent.

Three cautions.

1. Business sales include every office, store, hospital, school and factory. In North Dakota, New Mexico and Texas much of the increase is industrial load, including oil and gas operations; the data cannot separate that from data centers.
2. The commercial class alone gives a misleading picture. Commercial sales rose 81 percent in Oregon and 60 percent in Virginia over the period while industrial sales fell 17 and 23 percent, because utilities reclassified large customers. One Oregon cooperative's commercial sales went from 0.2 to 9.1 terawatt-hours as its industrial sales fell from 2.6 to 0.7. On the combined basis Oregon grew 35 percent and Virginia 40.
3. A state figure averages over utilities, and data centers cluster in a few of them.

![Figure 3](assets/data-centers-local-decisions/fig3_three_utilities_nonresidential_sales.png)
*Figure 3. Commercial plus industrial sales at three utilities known for data center load. Source: EIA Form EIA-861 [6]; Institute calculation. Data: `assets/data-centers-local-decisions/table_selected_utilities_by_year.csv`.*

At the utility level the change can be much steeper than at the state level. The Northern Virginia Electric Cooperative's business sales rose from 3.6 to 12.3 terawatt-hours in six years. Dominion Energy Virginia's rose from 51.7 to 70.1. Silicon Valley Power, the City of Santa Clara's utility, rose from 3.3 to 4.7; the utility reports that data centers account for 55 percent of its power use [7].

### How large one request can be

Virginia's legislative auditor describes a small data center as needing 5 to 20 megawatts and the largest new ones as drawing 100 to more than 200 megawatts each, with some planned campuses above 1,000 megawatts [8]. For scale, the Texas grid operator says one megawatt serves about 250 homes at peak [9]. Indiana Michigan Power told its regulator that new large loads would take its Indiana peak from about 2,800 megawatts to more than 7,000 by about 2030 [10].

Requests are not the same as load. Dominion reported 47,000 megawatts of data center capacity under contract in 2025 and forecasts 16,600 megawatts of data center demand by 2046 [11]. The Texas grid operator's preliminary 2026 forecast showed 367,790 megawatts by 2032 against a record peak of 91,155; the operator itself called the figure higher than expected growth and asked regulators to adjust it [9, 12]. A county reviewing an application is usually looking at a request.

## 3. Do data centers raise residential electricity bills?

The evidence points in two directions, and the mechanisms explain why.

### The two mechanisms

A utility's costs are largely fixed: plants, poles, wires. When a new customer uses capacity that already exists, those fixed costs are spread over more kilowatt-hours and the average price can fall. When a new customer requires new plants and transmission lines, the cost of building them is added, and how much lands on households depends on how regulators divide it. Berkeley Lab states both in one line: load growth "can increase or decrease retail prices," depending on the ability to use existing assets, the cost of new supply and delivery, and tariff structures [13].

### Evidence that rates have not risen with load so far

- Berkeley Lab and the Brattle Group found that from 2019 to 2025 the states with the highest load growth generally saw inflation-adjusted average retail prices fall, and that states with significant data center load did not break the pattern. For residential prices they describe the relationship as less clear [13].
- The Institute ran a separate check at the utility level. Among 933 utilities, the change in average residential price from 2019 to 2025 had almost no relationship to growth in commercial and industrial sales (Spearman correlation -0.08). The median residential price rose 20 percent in the quarter of utilities with the slowest business load growth and 19 percent in the quarter with the fastest. Among the 65 utilities whose business sales grew 50 percent or more, the median residential increase was 17 percent, against 19 percent for the rest.

![Figure 4](assets/data-centers-local-decisions/fig4_residential_price_vs_load_growth.png)
*Figure 4. Residential price change and business load growth, 933 utilities, 2019 to 2025. Source: EIA Form EIA-861 [6]; Institute calculation. Data: `assets/data-centers-local-decisions/table_utility_residential_price_vs_load_growth_2019_2025.csv`.*

- Virginia's auditor commissioned a cost-of-service study that found current rates "appropriately allocate costs to the customers responsible for incurring them, including data center customers" [8].
- An industry-funded study (paid for by Amazon, which reviewed it before publication) estimated that the data centers it examined generated $33,500 per megawatt in 2025 above the cost of serving them. The study says system-wide effects of total demand growth are outside its scope [14].

### Evidence that costs are shifting, or will

- The independent market monitor for PJM Interconnection (PJM), the grid operator serving 13 states and the District of Columbia, estimates that including data center load in the forecast raised capacity costs by $6.27 billion in the auction for 2028/2029 and by $29.4 billion across the last four auctions. The monitor concludes that "data center load growth is the primary reason for recent and expected capacity market conditions." It also states that these are model comparisons and "not forecasts or predictions" [15].

![Figure 5](assets/data-centers-local-decisions/fig5_pjm_capacity_cost_data_centers.png)
*Figure 5. Capacity market costs the PJM market monitor attributes to data center load. Source: [15]. Data: `assets/data-centers-local-decisions/fig5_pjm_capacity_cost_attributed_to_data_centers.csv`.*

- Virginia's auditor, in the same report that found today's rates fair, projects that a typical Dominion residential customer could pay $14 to $37 more per month by 2040 in constant dollars for generation and transmission built to meet data center demand [8].
- A Harvard Law School policy paper (not peer reviewed) examined nearly 50 regulatory proceedings and concluded that claims that data center costs are isolated from other customers cannot be verified from the public record [16].
- Berkeley Lab cautions that "past need not be prelude" and points to PJM as the example [13].

### What the data can and cannot settle

The price record through 2025 does not show households paying more where load grew fastest. That finding has four limits.

1. It ends in 2025. PJM capacity costs tied to data centers began reaching bills in mid-2025 and run through 2029.
2. The Institute's utility comparison covers utilities that sell bundled service. States where households buy energy separately from delivery, which include most of the PJM states, are largely outside it. Ohio and Maryland, both in PJM, saw residential prices rise 37 and 49 percent from 2019 to 2025 (Table A1); this analysis cannot say how much of that is data centers.
3. Prices are not bills, and averages hide rate design.
4. Correlation across utilities cannot separate data centers from fuel prices, storms, wildfire costs and grid replacement. EIA attributes recent residential increases to transmission and distribution spending and, in some regions, capacity auction prices [17]. California had the largest residential price increase of the 50 states (64 percent; only the District of Columbia's was larger) while its business electricity sales fell.

National context: EIA's average residential price was 16.48 cents per kilowatt-hour in 2024 and 17.23 in 2025, and 18.19 for January through September 2026 [18].

### What utility commissions have done

Since January 2025 regulators in at least seven states have approved tariffs or rules written for very large customers, and Arizona's approved a single contract on similar terms. The common terms are a size threshold, a minimum bill whether or not the power is used, a long contract, and collateral.

**Table 2. State utility commission decisions on large-load service, 2025**

| State and utility | Decision | Applies at | Minimum demand billed | Contract term |
| --- | --- | --- | --- | --- |
| Georgia, Georgia Power | Rule approved January 23, 2025 | More than 100 megawatts | Allowed; share not stated | Up to 15 years |
| Indiana, Indiana Michigan Power | Cause No. 46097, February 19, 2025 | 70 megawatts at one site | 80 percent | At least 12 years after a ramp of up to 5 |
| Ohio, AEP Ohio | Case 24-508-EL-ATA, July 9, 2025 | More than 25 megawatts | Up to 85 percent | Ramp of up to 4 years plus 8 |
| Kansas, Evergy (Docket 25-EKME-315-TAR) | November 6, 2025 | 75 megawatts | 80 percent | 12 years plus ramp of up to 5 |
| Michigan, Consumers Energy | Case U-21859, November 6, 2025 | 100 megawatts | 80 percent | 15 years |
| Missouri, Evergy | Case EO-2025-0154, November 13, 2025 | 75 megawatts | 80 percent | Ramp plus 12 years |
| Virginia, Dominion | Case PUR-2025-00058, November 25, 2025; effective January 1, 2027 | 25 megawatts and 75 percent load factor | 85 percent for delivery, 60 percent for generation | 14 years |
| Arizona, Tucson Electric Power | Docket E-01933A-25-0187, December 3, 2025 (one contract) | Not stated | Minimum billing; share not stated | 10 years |

Sources: commission orders and releases [10, 19 to 25]. The Ohio numeric terms are from the utility's tariff page.

Texas acted by statute: Senate Bill 6, signed June 20, 2025, directs the utility commission to set interconnection standards for loads of 75 megawatts or more [26]. Whether these tariffs fully protect other customers is the open question; Berkeley Lab notes "there is risk that the new tariff structures will be insufficient" [13].

## 4. Water

Good public data mostly does not exist. The United States Geological Survey's water-use program has no data center category and no longer estimates commercial water use at all [27]. The Government Accountability Office found in 2025 that companies "are generally not reporting details" of energy and water use [28].

What is published:

- **National, modeled.** Berkeley Lab estimates data centers consumed 66 billion liters of water on site in 2023 (about 17 billion gallons), up from 21.2 billion liters in 2014, and that the electricity they used accounted for nearly 800 billion liters more at power plants [2]. A peer-reviewed estimate for 2018 using a different method put on-site use about twice as high, which shows how much the answer depends on assumptions [29].
- **One state, measured.** Virginia's auditor collected utility records and found the industry used 2.1 billion gallons in 2023, just over a third of it reclaimed water, less than 0.5 percent of state withdrawals. Most data center buildings used about as much as a large office building (6.7 million gallons a year) or less. Eleven buildings each used more than 50 million gallons, and one used 243 million. At the six water utilities reviewed, data centers were 0.2 to 21 percent of water sold [8].
- **By cooling type.** Simulations by Berkeley Lab and others agree on the ranking: water-cooled chillers with cooling towers use the most water on site; air-cooled systems use little water and more electricity; liquid cooling paired with dry coolers can lower both [2, 30]. No source the Institute read publishes measured water use per megawatt-hour by cooling technology, so this report gives no such table.

For a local decision the practical point is that water use varies more than a hundredfold between buildings, depending on the cooling design, and the design is known at application.

## 5. Taxes, jobs and revenue

### State sales tax exemptions

The National Conference of State Legislatures counts at least 38 states with a tax incentive written for data centers, all of them including a sales tax exemption on equipment [31]. California is listed as having none.

Four states have published evaluations by a legislative auditor or a contracted university.

**Table 3. State evaluations of data center sales tax exemptions**

| State | Evaluation | Cost to the state | What the evaluation found |
| --- | --- | --- | --- |
| Virginia | Joint Legislative Audit and Review Commission, 2024 and 2026 [8, 32] | $1.42 billion in fiscal year 2025, state portion | 22 cents of state revenue returned per dollar, fiscal years 2021 to 2025. The auditor now assumes about half of data center activity happened because of the exemption |
| Georgia | Carl Vinson Institute for the state auditor, December 2025 [33, 34] | $474 million in fiscal year 2025 | 30 percent of construction attributed to the exemption. The state auditor's revised summary gives a fiscal return of 4 percent and an economic return of 289 percent for fiscal year 2025. The summary was reissued in January 2026 after the first version overstated jobs |
| Minnesota | Carl Vinson Institute for the Tax Expenditure Review Commission, December 2025 [35] | $68.7 million in 2024 | $0.98 of economic value added per dollar forgone, 2013 to 2024; no new data center qualified after 2020 |
| Washington | Joint Legislative Audit and Review Committee, 2026 (urban counties) [36] | $42.4 million, fiscal years 2023 to 2026 | Used only for refurbishment; 53 permanent jobs reported; auditor recommended letting it expire |

Texas publishes the cost without an evaluation: the Comptroller values the state's data center exemption at $1.02 billion in fiscal year 2025, rising to $1.75 billion in 2030 [59].

![Figure 6](assets/data-centers-local-decisions/fig6_virginia_exemption_by_year.png)
*Figure 6. Virginia's data center sales tax exemption, state portion. Source: [32]. Data: `assets/data-centers-local-decisions/fig6_virginia_exemption_by_fiscal_year.csv`.*

The evaluations agree on direction: the state treasury gets back less than it gives up. They differ on the wider economy. Georgia's finds economic value above the cost (in its revised summary); Minnesota's finds slightly below. The result turns on one assumption, the share of data centers that would have been built anyway, which Virginia's auditor revised from 90 percent caused by the exemption to about 50 percent in 2026 after new research [32, 37]. The state's economic development agency asked the auditor to show how sensitive the findings are to that number [32].

### Local revenue

Local governments tax the buildings and, in many states, the computer equipment. In fiscal year 2023 data centers paid $733 million of Loudoun County's $2,392 million in local tax revenue (31 percent) and $110 million of Prince William County's $1,522 million (7 percent). Local staff told the auditor the revenue allowed lower real estate tax rates and that data centers impose few direct service costs [8]. Loudoun County's own 2026 fact sheet projects data center revenue at $1.3 billion, 40 percent of its fiscal year 2027 budget, and advises other communities to spend such revenue on capital projects and one-time costs "to avoid becoming reliant" on it [57]. The county expects growth in that revenue to level off within five to ten years [58].

How much a county collects depends heavily on its own rate and depreciation schedule.

![Figure 7](assets/data-centers-local-decisions/fig7_local_revenue_same_data_center.png)
*Figure 7. Five-year local revenue from the same $150 million of data center equipment in eleven Virginia localities. Source: [8]. Data: `assets/data-centers-local-decisions/fig7_virginia_local_revenue_same_data_center.csv`.*

The same equipment yields $10.8 million over five years in one county and $0.4 million in another. Georgia's evaluation adds a caution about abatements: reliable data on local property tax abatements for data centers was hard to obtain, and it could assemble figures for only four projects [33].

### Jobs

Virginia's auditor reports about 50 full-time workers in a typical 250,000-square-foot data center, half of them contractors, earning about $100,000 a year on average, and about 1,500 workers on site at the height of construction, which lasts 12 to 18 months per building [8]. Statewide, its commissioned model attributes 74,000 jobs to the industry, 59,000 of them in the construction phase. Georgia's evaluation projects 1,873 permanent data center jobs statewide in 2025 [33].

National job counts differ by a factor of more than 40, and the difference is definitional. A study by the accounting firm PwC for the industry's trade association reports 1,005,080 direct jobs in 2024; it defines the industry as every business in the federal category for data processing and hosting, which the study says is broader than physical data centers [54]. Food & Water Watch, an advocacy group critical of data center development, estimates as few as 23,000 permanent jobs at data centers nationally by scaling Virginia's jobs per megawatt to the country [55]. A Brookings Institution brief on a study of about 1,500 facilities, which compared counties that got a data center with counties where an announced project was canceled, estimates roughly 100 to 200 jobs in a typical county and concludes that data centers "do create local jobs, though fewer than industry advocates claim" [56]. None of the three is peer reviewed.

No audit the Institute read reports jobs or revenue per megawatt, and this report does not compute one, because the audits measure jobs by building area and megawatts by utility forecast, on different bases.

## 6. Noise, backup generators and air permits

**Noise.** Virginia's auditor reviewed measurements at data centers that drew complaints: 40 to 59 decibels on the standard A-weighted scale, usually below the 55 or 60 decibel residential limits in Loudoun, Prince William and Fairfax counties. It found that a large majority of data centers draw no complaints, that at least 15 sites (10 percent) have, and that the sound is constant and low in frequency, which the A-weighted scale does not fully capture [8]. Prince William County revised its noise chapter for "steady tonal" sound effective May 1, 2026 [38]. Chandler, Arizona, sets no fixed number: a data center may not exceed the sound level measured at the site before construction [39].

**Backup generators.** Data centers keep diesel generators for outages. Virginia has about 8,000 permitted at data centers, an average of 54 per site, each typically one to three megawatts; actual 2023 emissions were 7 percent of what permits allowed, mostly from maintenance testing, and data centers were under 4 percent of regional nitrogen oxides emissions [8]. Federal rules allow emergency engines unlimited hours in an emergency and up to 100 hours a year for testing, of which up to 50 may be non-emergency use [40]. Local air effects near a site are less well measured; Virginia's environmental agency has begun a three-year monitoring study [8].

## 7. California

California is where the Institute's outreach begins, and it differs from the national picture in four ways.

**Load is small today and the requests are large.** The California Energy Commission puts existing data center demand at about 1,000 megawatts, about 2 percent of the state grid's peak. As of December 2025 utilities reported 23,278 megawatts of requested capacity. The Commission's adopted planning forecast reaches about 5,800 megawatts by 2040, and its higher scenario about 8,400 [41].

![Figure 8](assets/data-centers-local-decisions/fig8_california_requests_by_utility.png)
*Figure 8. Requested data center capacity by California utility and status, December 2025. Source: [41]. Data: `assets/data-centers-local-decisions/fig8_california_requests_by_utility.csv`.*

**The state has no sales tax exemption for data centers** [31]. Business equipment is assessed for property tax every year at market value [42].

**Who decides.** Cities and counties decide land use. The Energy Commission does not permit data centers. It has authority over backup generation of 50 megawatts or more, and may exempt projects up to 100 megawatts, after which the city or county takes over permitting [43]. Its current list shows 12 such data center projects, 6 exempted and 6 under review, most in Santa Clara and San Jose [44]. The Bay Area's air district, where most of these projects sit, permits the generators for emergency use only; other districts were not checked [45]. The Public Utilities Commission decides rates: in July 2025 it required customers connecting at transmission level in Pacific Gas and Electric territory to pay for transmission facilities up front, with refund terms deferred to a final decision that had not issued as of August 2026 [46].

**The law changed in September 2026.** The Governor signed seven data center bills on September 21, 2026 [47]. As described in legislative analyses of the versions before final passage, they require data center owners to report energy use to the Energy Commission (AB 1577); require applicants to give cities, counties and water suppliers information on water use (AB 2469, AB 2619); direct the Public Utilities Commission to create a rate class and tariffs for large energy users (AB 2383, SB 886) and assess rate structures (SB 1168); and make data centers ineligible for categorical exemptions under the California Environmental Quality Act (SB 887). A 2025 law (SB 57) asks the Commission to report by January 1, 2027 on whether data center costs shift to other customers. A 2025 water-reporting bill (AB 93) was vetoed.

**Local action.** San Francisco passed a 45-day citywide moratorium on October 6, 2026 [48]. Calaveras County filed an urgency moratorium on August 31, 2026 [49]. Silicon Valley Power reports 58 data centers and says it has signaled limited capacity since 2021 [7].

The Institute found no published figure for measured data center water use in any California city or water district.

## 8. What a planning commission can ask for

The list below is drawn from two documents: the ordinance the City of Chandler, Arizona, adopted in December 2022 [39], and a model ordinance guide published in April 2026 by the planning commissions of Chester and Montgomery counties, Pennsylvania [50]. It is a list of what other jurisdictions require, not a recommendation that any be adopted.

**Table 4. Submittals required by one adopted ordinance and one model ordinance**

| Subject | What is asked for | Where |
| --- | --- | --- |
| Electricity | Annual demand, supply sources, on-site storage and backup power, and documentation from the utility on interconnection | Model guide |
| Water | Certified statement of capacity from the public water authority, or a feasibility study for other sources; drought response plan; wastewater analysis | Model guide |
| Noise before construction | Baseline sound study by an acoustical engineer, including low-frequency bands | Both |
| Noise after construction | Measurement at the nearest residential property line, repeated annually for five years | Chandler |
| Generators | Public notice 24 hours before routine operation; testing limited to weekday daytime hours | Chandler |
| Neighbors | Mailed notice within half a mile; two neighborhood meetings before hearings | Chandler |
| Heat | Thermal impact mitigation plan | Model guide |
| End of life | Electronic waste plan; decommissioning plan | Model guide |
| Emergencies | Emergency response plan | Model guide |

Questions this report's evidence suggests are worth having answered in writing before a vote, whichever way the vote goes:

- How many megawatts at full build, and has the utility confirmed it can serve them? Under which tariff, and has the state commission approved one?
- What cooling design, and how many gallons a year at full build?
- How many generators, of what size, and what testing schedule?
- How many permanent jobs, and how many of them direct employees?
- What will the property tax yield be under the county's own rate and depreciation schedule, and is any abatement requested?
- Who pays if the project is approved and then not built out?

## 9. Local measures adopted on November 3, 2026

On November 3, 2026, 33 local measures on data centers were adopted in 8 states. Thirty are binding and three are advisory. They are the largest single body of new local law on the subject, and the table lists each one with what it does.

By type: 13 prohibitions above a size threshold (most often 25 megawatts), 7 temporary pauses of about six months, 5 prohibitions without a size threshold, 3 approval or financial conditions, 2 adoptions of township zoning, and 3 advisory questions. By state: Ohio 15, Maine 8, Kansas 4, Illinois 2, and one each in California, Florida, New Jersey and Wisconsin.

**Table 5. Local data center measures adopted on November 3, 2026**

| State | Jurisdiction | What the measure does | Type | Result confirmed on an official page |
| --- | --- | --- | --- | --- |
| California | City of Alhambra | Keeps the city's existing prohibition on data centers in every zone and requires a public vote to repeal it | Ban | Yes (county results; certification due in December) |
| Florida | City of Edgewater | Charter amendment prohibiting new data centers, including cloud, artificial intelligence, cryptocurrency-mining and colocation facilities | Ban | No (unofficial tally) |
| Illinois | City of Bloomington Township | Advisory question, adopted: supports a moratorium on large-scale data centers | Advisory (not binding) | Yes |
| Illinois | Morgan County | Advisory question, adopted: supports county restrictions on data centers | Advisory (not binding) | No (unofficial tally) |
| Kansas | City of Americus | Prohibits high-impact data centers and large battery storage systems | Ban | Yes |
| Kansas | City of El Dorado | Prohibits data centers over 10 megawatts and large battery storage systems for ten years | Ban above a size threshold | Yes |
| Kansas | City of Emporia | Prohibits data centers that draw more than 10 megawatts or use more than 100,000 gallons of water a day, in every zoning district | Ban above a size threshold | Yes |
| Kansas | City of Ottawa | Prohibits data centers that use more than 25 megawatts | Ban above a size threshold | Yes |
| Maine | Town of Brownfield | Pauses data centers of 5,000 square feet or more for 180 days, effective from September 16, 2026 | Temporary pause | Yes |
| Maine | Town of Eliot | Pauses all data center applications for 180 days and directs town boards to draft rules | Temporary pause | Yes |
| Maine | Town of Freedom | Temporary moratorium: no data center may be sited and town officials may not act on applications | Temporary pause | No (unofficial tally) |
| Maine | Town of North Berwick | Prohibits data centers of 25,000 square feet or more in every zoning district | Ban above a size threshold | Yes |
| Maine | Town of Peru | Pauses all data center applications and permits for 180 days | Temporary pause | Yes |
| Maine | Town of Sabattus | Pauses new or expanded data centers of 10,000 square feet or 20 megawatts or more until May 2, 2027 | Temporary pause | Yes |
| Maine | Town of Wells | Pauses data centers of 100,000 square feet or more for 180 days, effective from June 16, 2026 | Temporary pause | Yes |
| Maine | Town of Wiscasset | Pauses applications for new or expanded data centers for six months | Temporary pause | No (unofficial tally) |
| New Jersey | Town of Belvidere | Advisory question, adopted: the town should pursue a prohibition on data centers when it re-examines its master plan | Advisory (not binding) | No (unofficial tally) |
| Ohio | City of Conneaut | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | Yes |
| Ohio | City of Defiance | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Grove City | Requires a citywide vote before any development of 50 acres or more or one using more than 20 megawatts | Approval or financial condition | Yes |
| Ohio | City of Hubbard | Prohibits any data center of any size, including conversion of an existing building | Ban | Yes |
| Ohio | City of Oregon | Charter amendment capping data centers at 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Pataskala | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Piqua | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Sunbury | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Trenton | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Upper Sandusky | Charter amendment prohibiting data centers; the threshold is reported as 25 megawatts and was not confirmed | Ban above a size threshold | No (unofficial tally) |
| Ohio | City of Urbana | Charter amendment prohibiting data centers, with an exception for small private facilities | Ban | No (unofficial tally) |
| Ohio | Monroe Township | Adopts township zoning, giving the township land-use authority it did not have, including over a planned data center | Township zoning adopted | No (unofficial tally) |
| Ohio | Sprigg Township | Adopts township zoning, giving the township land-use authority it did not have, including over a planned data center | Township zoning adopted | No (unofficial tally) |
| Ohio | Village of Granville | Charter amendment prohibiting data centers that draw more than 25 megawatts | Ban above a size threshold | No (unofficial tally) |
| Ohio | Village of Perry | Requires a hyperscale data center seeking a tax abatement to post a bond first | Approval or financial condition | Yes |
| Wisconsin | City of Janesville | Requires a citywide vote to approve any agreement worth more than $450 million at a city-owned former factory site | Approval or financial condition | Yes |

Sources: official county and town results pages where marked; otherwise a privately maintained list of the measures [51 to 53]. Data: `assets/data-centers-local-decisions/table5_local_measures_adopted_2026-11-03.csv`.

Fourteen other local measures on data centers were decided the same day and not adopted: six would have permitted a specific project or allowed data centers as a land use (five in Ohio, one in Nevada), one would have required an independent review before approval (North Dakota), and seven were advisory questions on whether to allow data centers (Illinois, New Jersey and Ohio).

Three points for a reader comparing this table with other published counts. Ballotpedia counts 41 measures on that date and the private list counts 47; the six extra were placed on the agenda by local governing bodies in Kansas, Maine and New Jersey, and this table includes them. Ballotpedia's own list could not be opened, so which measures it counted was inferred from its published state and category totals. And 16 of the 33 results in the table rest on unofficial tallies, because an official county or town results page showing the result could not be found or read when checked on December 14, 2026. All 33 are reported as adopted.

## Methods

**Scope.** State and local decisions in the United States. Federal policy appears only as background. The report covers facilities that house computing equipment; Berkeley Lab's estimates exclude cryptocurrency mining.

**Sources and selection.** Preference went to primary documents: federal and state agencies, national laboratories, state legislative audit offices, utility commission orders, and peer-reviewed papers. Where a point is contested, the report cites the strongest available source on each side and labels industry-funded and advocacy-affiliated work in the text. Sources were read on November 27, 2026, and the newest edition of each was used.

**Electricity tables (Figures 2 to 4).** Data are the EIA Form EIA-861 detailed files for 2019 through 2025; EIA lists the 2025 data as final, released October 7, 2026 [6]. State totals sum megawatt-hours sold under bundled service, energy-only service and Texas retail providers, which reproduces EIA's own published totals exactly: the national figures for 2019 to 2021 and every state's commercial and total sales for 2019. Utility figures sum megawatt-hours carried on a utility's own wires (bundled plus delivery-only). The residential price comparison uses bundled-service utilities with at least 100,000 megawatt-hours of residential sales in both 2019 and 2025 and some business sales in 2019 (933 utilities); price is residential revenue divided by residential sales; prices are nominal. Code: `scripts/11_dc_eia_tables.py` and `scripts/12_dc_figures.py`. Every figure has its data table saved beside it.

**Local measures (Table 5).** The table starts from Ballotpedia's published counts and a privately maintained measure-level list, reconciled by state and category. Results were checked against official county or town pages where those pages could be read, on November 28 and again on December 14, 2026. Descriptions are condensed from the list's summary of each measure; the measure texts themselves were not opened.

**Other figures.** Figures 1 and 5 to 8 reproduce values printed in the cited documents. Figure 1 shows only values printed in the laboratory's text, since neither edition publishes its annual series as a table.

**Use of automated tools.** Artificial intelligence research tools were used to find and read sources, extract figures, run the calculations and draft text. Each quoted figure was matched against the source text by script or by eye during that process.

**Review.** The author is responsible for every statement in this report and verified its figures and citations before release. The report has not been peer reviewed by outside experts in power systems, water resources or public finance. Corrections are welcome at the address on saferi.org, and confirmed errors will be corrected with a dated note.

## Limits

- **No direct measurement.** National electricity and water totals are models. EIA's first data center surveys are pilots.
- **Business sales are a proxy.** Figures 2 to 4 show all commercial and industrial sales, which include factories and oil and gas operations as well as data centers.
- **The price analysis is descriptive.** It shows no association through 2025 among bundled-service utilities. It does not test causation, does not adjust for inflation, and largely omits the restructured states where capacity-market costs pass through to households.
- **Audits come from four states.** Virginia's is the most detailed and its market is the largest in the world, so its findings may not transfer to a county seeing its first application.
- **Water.** No measured data by cooling type; no measured California data.
- **Table 5** rests partly on unofficial tallies and on summaries of the measures, as stated in Section 9.
- **California bill descriptions** come from committee analyses of pre-final text. The seven 2026 laws are Statutes of 2026, Chapters 434 to 440.
- **Sources not read:** the Ohio and Kansas commission orders themselves (releases and tariff pages were used), Loudoun County's zoning text, and the Little Hoover Commission's 2026 report on data centers.
- **Not covered:** land use and farmland conversion, property values near data centers, health effects, electronic waste, and what the facilities are used for.

## Conflicts of interest

The author owns Priori Intelligence, a research and consulting company. No Priori Intelligence data, tools or funding were used in this report. The author is also President of SAFE Action, a separate 501(c)(4) organization. No outside funding supported this report.

## Appendix

**Table A1.** Electricity sales by sector and average residential price, 2019 and 2025, all 50 states and the District of Columbia: `assets/data-centers-local-decisions/table_state_electricity_sales_2019_2025.csv`.

**Table A2.** The 25 utilities with the largest growth in commercial plus industrial sales, 2019 to 2025: `assets/data-centers-local-decisions/table_utilities_largest_nonresidential_growth_2019_2025.csv`.

**Table A3.** California utilities, 2019 and 2025: `assets/data-centers-local-decisions/table_california_utilities_2019_2025.csv`.

**Table A4.** All 47 local data center measures decided on November 3, 2026, adopted and not adopted, with sources: `assets/data-centers-local-decisions/table_local_measures_decided_2026-11-03.csv`.

## References

1. Lawrence Berkeley National Laboratory. United States Data Center Energy Usage Report: 2025 Update. LBNL-2001758, June 2026. https://escholarship.org/content/qt33m6w3x0/qt33m6w3x0.pdf
2. Shehabi A, et al. 2024 United States Data Center Energy Usage Report. Lawrence Berkeley National Laboratory, LBNL-2001637, December 2024. https://escholarship.org/content/qt32d6m0d1/qt32d6m0d1.pdf
3. U.S. Energy Information Administration. Electricity use for commercial computing could surpass space cooling, ventilation. Today in Energy, June 25, 2025. https://www.eia.gov/todayinenergy/detail.php?id=65564
4. U.S. Energy Information Administration. EIA launches pilot survey on energy use at data centers. March 25, 2026. https://www.eia.gov/pressroom/releases/press585.php
5. U.S. Energy Information Administration. Letter from the Administrator on data center data collection, April 9, 2026. https://www.warren.senate.gov/wp-content/uploads/media/doc/sen_elizabeth_warren_-_eia.pdf
6. U.S. Energy Information Administration. Annual Electric Power Industry Report, Form EIA-861 detailed data files. Final 2025 data released October 7, 2026. https://www.eia.gov/electricity/data/eia861/
7. Silicon Valley Power, City of Santa Clara. AI's Grid Impacts, presentation to the California Assembly joint oversight hearing, January 28, 2026. https://autl.assembly.ca.gov/media/1404
8. Virginia Joint Legislative Audit and Review Commission. Data Centers in Virginia. Report 598, December 9, 2024. https://jlarc.virginia.gov/pdfs/reports/Rpt598.pdf
9. Electric Reliability Council of Texas. ERCOT Fact Sheet, November 2026. https://www.ercot.com/files/docs/2022/02/08/ERCOT_Fact_Sheet.pdf
10. Indiana Utility Regulatory Commission. Order, Cause No. 46097, February 19, 2025. https://www.in.gov/iurc/files/ord_46097_021925.pdf
11. Dominion Energy. Letter to PJM Load Analysis Team on data center load, January 6, 2026. https://www.pjm.com/-/media/DotCom/planning/res-adeq/load-forecast/dominion-documentation.pdf
12. Electric Reliability Council of Texas. ERCOT releases preliminary long-term load forecast for 2026 to 2032, April 15, 2026. https://www.ercot.com/news/release/04152026-ercot-releases-preliminary
13. Lawrence Berkeley National Laboratory and The Brattle Group. Retail Electricity Price Trends and Drivers: Data Update, 2026 Edition, July 2026. https://eta-publications.lbl.gov/sites/default/files/2026-07/retail_price_trends_2026_edition_julyupdate.pdf
14. Energy and Environmental Economics, Inc. Tailored for Scale: Designing Electric Rates and Tariffs for Large Loads. December 2025. Funded by Amazon. https://www.ethree.com/wp-content/uploads/2025/12/RatepayerStudy.pdf
15. Monitoring Analytics (Independent Market Monitor for PJM). Analysis of the 2028/2029 RPM Base Residual Auction, Part A. October 30, 2026. https://www.monitoringanalytics.com/reports/Reports/2026/IMM_Analysis_of_the_20282029_RPM_Base_Residual_Auction_Part_A_20261030.pdf
16. Harvard Electricity Law Initiative. Extracting Profits from the Public: How Utility Ratepayers Are Paying for Big Tech's Power. March 2025. https://eelp.law.harvard.edu/wp-content/uploads/2025/03/Harvard-ELI-Extracting-Profits-from-the-Public.pdf
17. U.S. Energy Information Administration. Short-Term Energy Outlook, October 2026. https://www.eia.gov/outlooks/steo/archives/Oct26.pdf
18. U.S. Energy Information Administration. Electric Power Monthly, Table 5.3, released November 24, 2026. https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_3
19. Georgia Public Service Commission. PSC approves rule to allow new power usage terms for data centers, January 23, 2025. https://psc.ga.gov/site/assets/files/8617/media_advisory_data_centers_rule_1-23-2025.pdf
20. Public Utilities Commission of Ohio. PUCO orders AEP Ohio to create data center specific tariff, July 9, 2025. https://puco.ohio.gov/news/puco-orders-aep-ohio-to-create-data-center-specific-tariff
21. Kansas Corporation Commission. KCC approves large load rate plan with consumer protections, November 6, 2025. https://www.kcc.ks.gov/news-11-6-25
22. Michigan Public Service Commission. MPSC approves terms of service between Consumers Energy and data centers, November 6, 2025. https://www.michigan.gov/mpsc/commission/news-releases/2025/11/06/mpsc-approves-terms-of-service-between-consumers-energy-and-data-centers
23. Missouri Public Service Commission. Report and Order, Case No. EO-2025-0154, November 13, 2025. https://efis.psc.mo.gov/Document/Display/859501
24. Virginia State Corporation Commission. Final Order, Case No. PUR-2025-00058, November 25, 2025. Read from a copy hosted by a public radio station: https://npr.brightspotcdn.com/b6/ac/706130b64d2b8eee6a9832b97e48/20251125-virginiascc-dominionenergyruling.pdf
25. Arizona Corporation Commission. ACC approves TEP energy supply agreement, December 5, 2025. https://www.azcc.gov/news/home/2025/12/05/acc-approves-tep-energy-supply-agreement--ensures-customer-protections-from-costs-related-to-data-center-project
26. Texas Legislature Online. Senate Bill 6, 89th Legislature, bill history. https://capitol.texas.gov/BillLookup/History.aspx?LegSess=89R&Bill=SB6
27. U.S. Geological Survey. Water Use in the United States. https://www.usgs.gov/mission-areas/water-resources/science/water-use-united-states
28. U.S. Government Accountability Office. Artificial Intelligence: Generative AI's Environmental and Human Effects. GAO-25-107172, April 2025. https://www.gao.gov/assets/gao-25-107172.pdf
29. Siddik MAB, Shehabi A, Marston L. The environmental footprint of data centers in the United States. *Environmental Research Letters.* 2021;16:064017. https://doi.org/10.1088/1748-9326/abfba1
30. Lei N, Lu J, Shehabi A, Masanet ER. The water use of data center workloads: a review and assessment of key determinants. *Resources, Conservation and Recycling.* 2025;219:108310. https://doi.org/10.1016/j.resconrec.2025.108310
31. National Conference of State Legislatures. Subsidizing Servers: How States Are Competing to Attract Data Centers. Updated April 1, 2026. https://www.ncsl.org/fiscal/subsidizing-servers-how-states-are-competing-to-attract-data-centers
32. Virginia Joint Legislative Audit and Review Commission. Economic Development Incentives 2026: Spending and Performance. Report 623, November 9, 2026. Commission draft as posted; a final version had not been posted when this report was published. https://jlarc.virginia.gov/pdfs/reports/Rpt623.pdf
33. Carl Vinson Institute of Government, University of Georgia. Tax Incentive Evaluation: Georgia Data Center Sales and Use Tax Exemption. December 2025. https://open.ga.gov/openga/report/downloadFile?rid=33298
34. Georgia Department of Audits and Accounts. Data Center Tax Exemption summary, revised January 2026. https://www.audits2.ga.gov/wp-content/uploads/2025/12/Data-Center-Tax-Exemption-Summary-Revised.pdf
35. Carl Vinson Institute of Government, University of Georgia. Tax Expenditure Evaluation: Minnesota Data Center Equipment Exemption. December 2025. https://www.lbo.mn.gov/terc/meetings/2026/2026_01_15/UGA_Data_Center_Evaluation_Report.pdf
36. Washington State Joint Legislative Audit and Review Committee. 2026 tax preference review: Data Centers in Urban Counties, proposed final report. https://leg.wa.gov/jlarc/taxReports/2026/data/b/report.html
37. Rephann TJ, Ferreira J-P, Scheffel M. Understanding data center location decisions: evidence on the role of state tax incentives. *State and Local Government Review.* 2026. https://doi.org/10.1177/0160323x261496559 (cited by [32]; the Institute read the abstract, not the full text. Rephann is also the economic analyst named in [32], so this study is not independent of it.)
38. Prince William County, Virginia. Steady Tonal Noise. https://www.pwcva.gov/department/public-works/steady-tonal-noise
39. City of Chandler, Arizona. Ordinance No. 5033, data centers, adopted December 2022. https://www.chandleraz.gov/sites/default/files/departments/development-services/PLH22-0053-Ordinance-No-5033-Data-Center.pdf
40. Code of Federal Regulations, Title 40, sections 60.4211(f) and 63.6640(f), as of November 20, 2026. Read through the Electronic Code of Federal Regulations data service: https://www.ecfr.gov/api/versioner/v1/full/2026-11-20/title-40.xml?part=60&section=60.4211
41. California Energy Commission. Data Center Methodology Memo, supporting document for the 2025 Integrated Energy Policy Report forecast, April 15, 2026. https://www.energy.ca.gov/sites/default/files/2026-04/Data_Center_Methodology_Memo_ada.pdf
42. California State Board of Equalization. Personal Property (property tax questions and answers). https://www.boe.ca.gov/proptaxes/faqs/faqsprop-pp.htm
43. California Energy Commission. Data Centers (topic page). https://www.energy.ca.gov/programs-and-topics/topics/data-centers
44. California Energy Commission. Power Plant Listing. https://www.energy.ca.gov/proceedings/power-plant-listing
45. Bay Area Air Quality Management District. Data Centers and the Air District, updated October 16, 2026. https://www.baaqmd.gov/Rules-and-Compliance/Data-Centers
46. California Public Utilities Commission. Administrative Law Judge's ruling, Application 24-11-007, August 7, 2026. https://docs.cpuc.ca.gov/PublishedDocs/Efile/G000/M613/K880/613880295.PDF
47. Office of the Governor of California. Governor Newsom signs data center laws, September 21, 2026. https://www.gov.ca.gov/2026/09/21/governor-newsom-signs-most-comprehensive-data-center-laws-in-the-nation-providing-communities-more-control-on-water-electricity-and-land-use/
48. City and County of San Francisco. Ordinance No. 215-26, File No. 261021, passed October 6, 2026. https://sfgov.legistar.com/View.ashx?GUID=0D64F8D0-CC14-4381-B478-34110A8F73EE&ID=16074405&M=F
49. Calaveras County. Notice of Exemption, temporary moratorium on data centers, August 31, 2026. https://ceqanet.lci.ca.gov/2026081121
50. Chester County Planning Commission and Montgomery County Planning Commission, Pennsylvania. Data Center Ordinance Guide, Version 1.0, April 2026. https://www.chescoplanning.org/UandI/DataCenters/pdf/DataCenterOrdinanceGuide.pdf
51. Ballotpedia News. Results summary for 41 local data center measures decided November 3, 2026. Published November 6, 2026. https://news.ballotpedia.org/2026/11/06/voters-favored-limiting-data-center-development-in-40-of-41-local-ballot-measures-on-nov-3/
52. Ballotpedia News. Count of local data center measures decided in 2026. Published November 15, 2026. https://news.ballotpedia.org/2026/11/15/voters-have-decided-on-47-measures-related-to-data-centers-in-2026-in-december-they-will-consider-four-more/
53. Redbud Consulting. Privately maintained list of local data center measures, 2026, with unofficial tallies. https://datacentersontheballot.com/
54. PwC, for the Data Center Coalition (industry trade association). Economic contributions of U.S. data centers, 2023 to 2024 (report highlights, 2026) and Economic Contributions of Data Centers in the United States, 2017 to 2023 (February 2025). https://www.centerofyourdigitalworld.org/2026-impact-study
55. Food & Water Watch (advocacy organization). Artificial Jobs: The Illusion of Big Tech's Data Center Employment Claims. January 2026. https://www.foodandwaterwatch.org/wp-content/uploads/2026/01/RB_2601_DataCenterJobs.pdf
56. Brookings Institution. New evidence on data center employment effects. 2026. https://www.brookings.edu/articles/new-evidence-on-data-center-employment-effects/
57. Loudoun County, Virginia. Data Centers in Loudoun County (fact sheet, as of September 1, 2026). https://www.loudoun.gov/DocumentCenter/View/222193
58. Loudoun County, Virginia. Data Centers: Tax Revenues and County Budget. https://www.loudoun.gov/6409/Tax-Revenues-County-Budget
59. Texas Comptroller of Public Accounts. Tax Exemptions and Tax Incidence: A Report to the Governor and the 89th Legislature. January 2025. https://comptroller.texas.gov/transparency/reports/tax-exemptions-and-incidence/2025/96-463.pdf

---

Suggested citation: Gregory M. Newkirk, Ph.D.. (2026). Data centers: what local governments decide, and what the evidence shows (Report, version 1.0). Science and Freedom for Everyone Foundation. https://saferi.org/library/data-centers-local-decisions
