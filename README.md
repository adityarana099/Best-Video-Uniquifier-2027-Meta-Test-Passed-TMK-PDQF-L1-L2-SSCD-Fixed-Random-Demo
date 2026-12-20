# Best Video Uniquifier 2027 — Meta Test Passed ⭐ (TMK+PDQF Levels 1 & 2, SSCD Fixed & Random)

A Windows video editor for comparing an edit with its original. Inspect both versions at the same timestamp, switch audio tracks and jump to the frames with the highest similarity.

**Public showcase** · The source code and application are private. “Passed” refers to two local comparisons using the tests below. Meta has not certified these results.

## Smartly done

| Process | Compare |
| :---: | :---: |
| [![Drop videos, choose an outro and select editing options](screenshots/process.png)](screenshots/process.png) | [![Choose an original video and its edit for comparison](screenshots/compare.png)](screenshots/compare.png) |

- **Edit one clip or a folder.** Set the framing, caption timing and outro for each clip. Keep the original shot order or allow cuts.
- **Review a shot plan.** Optional ChatGPT editing shares sampled frames and timing with OpenAI. Video rendering stays on your PC.
- **Try another version.** Each edit starts from the original. Keep the earlier versions and compare the new result on the same sample positions when available.

## Test results

Both clips were measured without the added outro. **200 Applications** had the lower overall scores. **The AI App Test** had fewer individual frames over the limit.

| Measurement | 200 Applications | The AI App Test |
| :--- | ---: | ---: |
| TMK+PDQF Level 1 · Average picture | 0.397 | 0.630 |
| TMK+PDQF Level 2 · Timeline | 0.402 | 0.651 |
| SSCD · Highest sample average | 0.501 | 0.604 |
| SSCD · Peak random frame | 0.734 | 0.641 |
| Random frames at or above 0.70 | 5 of 96 | 0 of 96 |
| Chromaprint · Audio bits that differed | 33.75% | 26.06% |
| **Local visual verdict** | **No match** | **No match** |

The local test requires both TMK levels and all SSCD sample averages to be below **0.70**. An individual frame can exceed the limit even if the average passes. Audio is measured separately. These scores do not predict how a social platform will classify an upload.

<details>
<summary><strong>View the 200 Applications comparison screen</strong></summary>

![Detailed comparison showing both TMK levels and the fixed and random SSCD results](screenshots/results.png)

</details>
