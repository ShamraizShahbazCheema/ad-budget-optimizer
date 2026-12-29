# Presentation and viva notes

## 2-minute talk
1. **Problem.** Management asks where to spend the next Rs. 1 million across five platforms.
2. **Data.** I simulated 100,000 ad records for 2025, about Rs. 11.8 million of spend.
3. **Metrics.** Google has the best ROAS (5.09). YouTube has the lowest (1.76).
4. **Engine.** It learns how revenue rises with spend, then gives each Rs. 10,000 to the platform where it adds the most.
5. **Answer.** Facebook 38%, Google 30%, Instagram 22%, TikTok 5%, YouTube 5%. Expected gain: about 3% over the past split.
6. **Big Data.** I ran the same job in Pandas, MapReduce and Spark, from 10,000 to 10 million records. Pandas won up to 1 million. At 10 million, MapReduce (20.5 s) and Pandas (21.2 s) were nearly equal, and Spark took 29.7 s.
7. **Limitation.** The data is simulated and everything ran on one machine.

## Likely questions
- **Why not put it all on Google?** ROAS is a past average. As spend rises, each extra rupee earns less (diminishing returns).
- **How do you calculate ROAS for a platform?** Total revenue divided by total spend. I do not average the ROAS of each row, because tiny ads would count as much as large ones.
- **CPA and CAC?** CPA is the cost of one order. CAC is the cost of one *new customer*. They are the same only if every order comes from a new customer.
- **What is `b`?** It shows how fast returns fall. If `b` is 0.65, doubling the spend raises revenue about 57%, not 100%.
- **How do you know the engine works?** I set the true `b` when creating the data, so I could compare. Facebook, Instagram and Google were within 0.03. TikTok and YouTube were about 0.09 too high, because they have fewer sales to learn from.
- **Why 5% and 40%?** Business rules: keep testing every platform, and do not depend on one. TikTok and YouTube are at the 5% minimum.
- **What are map, shuffle and reduce?** Map: each worker totals its own part of the file. Shuffle: the same keys go to the same reducer. Reduce: add the totals.
- **Is this Hadoop?** No. It is my Python version of the model on one machine. Hadoop adds a distributed file system, fault recovery and many machines.
- **Why can Pandas win on small data?** Starting workers or planning a Spark job costs time. Small files finish before that cost is recovered.
- **Why was Spark slowest?** Colab gives one machine with 2 cores. Spark still pays for planning and managing tasks, but has no extra machines to gain from. Its gap to Pandas fell from 34 times at 10,000 records to 1.4 times at 10 million.
- **Then why use Spark?** It handles data larger than memory, spreads work over many machines and recovers from failures.
