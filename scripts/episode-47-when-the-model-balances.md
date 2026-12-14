# The Deal Desk, episode 47: When the model balances, or what Vista paid for Tibco's share count
In twenty fourteen a spreadsheet counted four million Tibco shares twice, and every sum still worked. This time round, the three statements together: when the model balances, how you know it's right. Then Koç Holding buys most of Güntner.

---

MARCO: This is The Deal Desk, episode forty-seven. In episode five you learnt how the three statements link, and why a model has to balance. Today, the question after that one. When the model balances, how do you know it's right? We start with a spreadsheet whose sums all worked, and which still moved a price by about one hundred million dollars.

SOFIA: Whose spreadsheet?

MARCO: Tibco Software, the Californian software company. On the twenty-ninth of September twenty fourteen, Tibco announced it would be bought by Vista Equity Partners, the private equity firm, for twenty-four dollars a share in cash. The deal was worth about four point three billion dollars including net debt, and the equity was meant to be worth about four point two four billion.

SOFIA: Where's the problem?

MARCO: In the share count. Equity value is the price per share times the number of shares. Tibco and its adviser, Goldman Sachs, prepared a table of every share and every award to employees, and Goldman sent it to the bidders. About four point one million unvested restricted shares appeared twice: once among the shares outstanding, and again among the awards.

SOFIA: And nobody noticed?

MARCO: Not before the signing, because every formula worked. On the fifth of October, eight days after the deal was signed, a Goldman employee reading the draft document for shareholders wrote that the aggregate value calculation doesn't look right. With the shares counted once, twenty-four dollars a share was worth about four point one four billion. About one hundred million dollars less, or roughly fifty-eight cents a share.

SOFIA: So the shareholders could just ask Vista for the missing hundred million.

MARCO: One sued. In November the Delaware court refused to stop the vote. The shareholder argued the deal was really about the total, but what both sides had signed was twenty-four dollars a share. Vista had used the same wrong table, and a Vista executive testified that one of his reactions was pleasure. The vote went ahead at twenty-four dollars.

SOFIA: So the lesson is: check the share count.

MARCO: That's one lesson. The bigger one: a model can agree with itself and still be wrong. Every check that compared one cell with another passed. The check that worked was a person looking at the total and asking whether it made sense.

SOFIA: But a three statement model is different. If it balances, everything links. Assets equal liabilities plus equity. That's the proof.

MARCO: First trap. The balance check proves the statements agree with each other. It doesn't prove any of them is true. Type revenue growth of fifty percent instead of five, and the model balances perfectly. It just balances around the wrong company.

SOFIA: Then what does the balance check catch?

MARCO: Broken links. A cash flow line with no partner on the balance sheet, or a sign flipped in one place but not the other. And the bad habit: a model is off by five million, so somebody types five million into other liabilities. That's a plug. It turns the warning light off without fixing anything.

SOFIA: So what do you check instead?

MARCO: Three layers. First, the ties. The balance sheet balances every year, and closing cash on the cash flow statement equals cash on the balance sheet. Second, the roll-forwards. Opening retained earnings, plus net profit, minus dividends, gives closing retained earnings. The same for fixed assets and debt. Third, the sense checks: growth, margins, the tax rate, and how many days customers take to pay. The first two layers test the wiring. Only the third tests the numbers.

SOFIA: Show me in numbers.

MARCO: Harbour, our company from the last three episodes. This year, revenue of five hundred million euros, and customers owe it one hundred million. Receivables are twenty percent of revenue, or about seventy-three days. Next year, the forecast says revenue grows ten percent, to five hundred and fifty.

SOFIA: So receivables should be one hundred and ten. They go up ten, which is ten million of cash going out.

MARCO: Right. Now an analyst types receivables at ten percent of revenue for next year, instead of twenty. One keystroke. Receivables come out at fifty-five. They fall by forty-five, so the model shows forty-five million of cash coming in.

SOFIA: And the balance check?

MARCO: Passes. Receivables are down forty-five, cash is up forty-five, both on the asset side. The cash flow statement uses the same forty-five, so the cash ties too. Every wiring check is green.

SOFIA: So the model is wrong by forty-five.

MARCO: Second trap. By fifty-five. The right answer was ten going out. The model shows forty-five coming in. That's fifty-five million euros of cash that doesn't exist. And it compounds: less debt, less interest, more profit, every year after.

SOFIA: How would I catch it?

MARCO: The sense check. Customers paid in about seventy-three days this year. The model says they'll pay in about thirty-seven next year. Nothing in the business explains that. It's last episode's lesson again: working capital doesn't halve by itself.

SOFIA: And if I don't know what normal looks like?

MARCO: Then use a flex test. Change one input and check the output moves the right way, by the right amount. Push depreciation up ten million, with tax at twenty-five percent. If cash doesn't rise by two and a half, something's wired wrong.

MARCO: What they'll ask you. First: your model doesn't balance. What do you do?

SOFIA: Find the difference and put it in cash, so the model works, then fix it later.

MARCO: That's the plug, and an interviewer will wince. Strong answer: find the first year it breaks, because every year after just inherits the error. Then look at the size of the gap. If it equals a number in the model, that line is probably missing a link. If it's exactly twice a number, a sign is flipped: something was added that should have been taken off. Then go down the cash flow statement line by line, and check each one has a partner on the balance sheet.

SOFIA: Second?

MARCO: Your model balances. Are you done?

SOFIA: Mostly. If it balances, the links are right, so the outputs should be right.

MARCO: Half the answer. Strong answer: balancing proves consistency, not truth. Then the checks. Cash ties to the balance sheet, the roll-forwards work, there are no plugs or numbers typed inside formulas, and the ratios make sense against history. Trace the key inputs to their source, the share count above all. Then add Tibco: a table everyone used, a double count nobody saw, one hundred million dollars.

SOFIA: Third?

MARCO: Why does a three statement model often have a circular reference, and what do you do about it?

SOFIA: A circular reference is an error. Excel warns you, so you delete it.

MARCO: Not here. Strong answer: interest depends on debt, debt depends on the cash left over, and cash depends on interest. Charge interest on average debt and the loop is real. Either use iterative calculation, with an on-off switch to break the loop if the model blows up, or charge interest on opening debt, which removes the loop at a small cost in accuracy.

SOFIA: Deal of the day?

MARCO: A European one, with today's checks inside it. On Monday the seventh of December, Koç Holding, the Turkish conglomerate, announced it would buy seventy-five percent of Güntner, a German maker of cooling systems, from its owner, A-HEAT. A-HEAT keeps the other twenty-five percent. Güntner employs nearly seven thousand people, has factories in five countries, and its dry coolers go into data centres.

SOFIA: What's the price?

MARCO: The deal values all of Güntner's shares at one point six eight five billion euros. Koç's filing in Istanbul gives the funding: a loan of six hundred and fifty million from Morgan Stanley, M-U-F-G and I-N-G, and seven hundred and seventy-six point two five million from Koç, which is seventy-five percent of what's left after the loan.

SOFIA: Let me check. One point six eight five billion minus six hundred and fifty million is one billion and thirty-five million. Three quarters of that is seven hundred and seventy-six and a quarter. It ties.

MARCO: Good, that's a tie check. The other quarter, about two hundred and fifty-nine million, goes with A-HEAT's twenty-five percent. But notice the filing says it excludes transaction costs. Sources and uses can balance and still leave out the advisers' bill.

SOFIA: And the multiple. Güntner expects EBITDA of about one hundred and twenty-five million euros this year. One point six eight five billion over one hundred and twenty-five million is about thirteen and a half times E-V to EBITDA.

MARCO: Third trap. The announcement calls one point six eight five billion an equity value: the value of the shares. EBITDA belongs to lenders and shareholders together, so it goes with enterprise value. To get there you'd add Güntner's net debt, and the announcements don't give it. So thirteen and a half is equity value over EBITDA, not an E-V multiple, and we won't invent the debt.

SOFIA: Can we at least sense check the forecast?

MARCO: Revenue for the year to November twenty twenty-five was six hundred and eighty-three million euros. For the year to November twenty twenty-six, Güntner expects about nine hundred and twenty, growth of more than thirty percent. EBITDA is up thirty-three percent, to about one hundred and twenty-five.

SOFIA: Growth of a third in one year. That sounds too good. I'd flag it.

MARCO: Fourth trap: check before you flag. Revenue up about thirty-five percent and EBITDA up thirty-three means the margin barely moved, a little under fourteen percent in both years. The numbers agree with each other, and with data centre demand. What you'd still ask about: both years are unaudited, and the second has only eleven months of actual results. Consistent isn't the same as audited. Completion is expected in the first half of twenty twenty-seven, after approval by A-HEAT's shareholders and competition authorities.

MARCO: Quiz. For you listening. Question one: Harbour's revenue rises from five hundred to five hundred and fifty million euros. Receivables should stay at twenty percent of revenue, but the model uses ten. By how much does it overstate cash? Question two: your model is out of balance by exactly twice the value of one line. What's the most likely cause? Question three: your three statement model balances in every year. What does that prove? Question four: Koç values all of Güntner's shares at one point six eight five billion euros, and Güntner expects EBITDA of about one hundred and twenty-five million. What is thirteen and a half times? Question five: interest on average debt creates a circular reference. How do you deal with it?

MARCO: Pause here if you want to think it through.

MARCO: Answers. One: fifty-five million euros. The right answer was ten going out, and the model shows forty-five coming in. Two: a flipped sign on that line. Something was added that should have been taken off. Three: that the statements agree with each other, not that any of them is right. Four: equity value over EBITDA. An E-V multiple needs Güntner's net debt, which wasn't disclosed. Five: iterative calculation with a switch to break the loop, or interest on opening debt.

SOFIA: So when the model balances, I don't stop. I ask whether a real company could produce those numbers.

MARCO: That's the advanced version. Tomorrow, episode forty-eight, working capital again, and the question after that one: when a seller tidies up working capital before a sale, how does the buyer get it back?
