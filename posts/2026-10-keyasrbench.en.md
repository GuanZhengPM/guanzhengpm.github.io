## 1. [Single Digits] ASR Looks Excellent on Benchmarks, but Products Still Need Just as Much Correction

Everyone has probably felt the progress in ASR over the past two years. Look through the technical reports: on familiar benchmarks such as AISHELL, LibriSpeech, WenetSpeech, and Fleurs, models including Qwen3-ASR, Seed-ASR, Whisper, and GLM-ASR generally report single-digit CER or WER, with some test sets down to one or two percent. Judging only by those numbers, ASR looks like a problem that is almost finished.

Yet teams building audio and video subtitles, in-car voice assistants, and voice input methods do not seem to have removed their correction systems just because model scores look good. They still maintain hotword lists. Contacts, playlists, and app names are injected into the system. Meeting products feed participant lists and materials to the model. Input methods remember words that users corrected manually and prioritize them next time, then attach an LLM for further correction.

So here is the question: if error rates are already in the single digits, why do products still need so many additional layers? The benchmark probably has a problem. It either does not reflect the real problem or does not reproduce how errors actually feel to users.

## 2. [One Wrong Word] When Claude Code Becomes Cloud Code, the Whole Term Is Wrong

Consider an example we often encounter in everyday work.

When people discuss coding agents, Claude Code is easily recognized as Cloud Code. Our data contains an English sentence that mentions both Codex and Claude Code. Qwen3-ASR-0.6B and 1.7B both transcribed Claude Code as Cloud Code, while GLM-ASR-Nano produced codec and cloud code. Qwen3-ASR-1.7B had a WER of only 1.69% on this sentence, so the transcription appears fine by the usual metric. But the error adds noise for both people and models later in the workflow, such as when preparing meeting notes or searching for more information. In an unfamiliar field, someone may have to check word by word to determine the correct term and spelling.

The problem is even more obvious in Chinese. Names such as StepFun and Moonshot AI are already difficult to recognize accurately, and the data contains several typical examples.

One sentence mentions both GeekPark and Unitree Robotics. None of the six models recognized both correctly. The Chinese name 极客公园 was rendered in five different wrong forms, including 极公源, 极工源, 极光源, 极光园, and 极公园. Half of the models rendered 宇树科技 as the homophone 语数科技. The sentence-level CER was between 6% and 10%, which does not look bad in isolation.

Another sentence about agents contains the Chinese terms for long-horizon tasks and autonomous agents. The first became “Great Wall tasks” or “Long March tasks,” while the second became “self-made agents.” Only StepAudio recognized both terms correctly among the six models. Interestingly, StepAudio's CER for the sentence was 4.76%, the same as Qwen3-ASR-0.6B, yet both keywords were wrong in the Qwen transcription.

Each example is off by only one or two Chinese characters. CER looks low, but the meaning has completely changed.

These errors share a pattern: they tend to occur at the most information-dense positions in a sentence. Few people care if fillers such as “well,” “then,” or “actually” are recognized incorrectly. Errors in a person's name, company, product, version number, or technical term can change the meaning of the entire sentence.

## 3. [A Different Question] What Do We See If We Count Only Keywords?

So I put together a benchmark called KeyASRBench. The idea is simple: instead of calculating the error rate over the entire sentence, we check whether each keyword is recognized in full.

A keyword is a complete span whose error would invalidate the information in the sentence: a person's name, company, product, technical term, or phrase containing a version number. Each keyword is either fully correct or wrong. If Claude Code becomes Cloud Code, it is wrong; there is no partial credit. The metric is KER, or Keyword Error Rate: the number of keyword occurrences not recognized correctly divided by the total number of keyword occurrences.

Why not use weighted WER? I considered it, but the weights are hard to define. Should an entity count two, five, or ten times as much as an ordinary word? Should the weights be the same for subtitles, cars, finance, and healthcare? Change the weights and the ranking may change, even though the user experience has not. By comparison, the question “Does this term have to be correct in this sentence?” is clearer to judge and easier to review.

The first version contains ten hours of Chinese and English data, five hours per language, drawn mainly from podcasts, roundtables, and technical discussions. It has 1,501 clips, each with at least one keyword, and 4,672 keyword occurrences in total. We evaluated seven models: Qwen3-ASR-0.6B, Qwen3-ASR-1.7B, GLM-ASR-Nano, Whisper large-v3-turbo, MOSS-Transcribe-Diarize, StepAudio 3 ASR Max from StepFun, and Doubao ASR 2.0 from Volcano Engine. Every system received audio only, with no hotwords or context.

![Chinese CER and English WER compared with keyword error rate](./assets/2026-10-keyasrbench-cer-wer-vs-ker.png)

In the chart above, Chinese is on the left and English is on the right. The green bars show CER or WER, and the orange bars show KER.

The first thing to notice is that the two bars are on different scales. CER and WER are generally between 5% and 13%, while KER ranges from 12% to 52%. In Chinese, KER is usually four to seven times the CER. Roughly speaking, on this dataset, five to thirteen characters out of every hundred are wrong, but twenty to fifty of every hundred keywords are wrong. The errors are not evenly distributed; they concentrate on keywords.

The second observation is that the rankings do not match. This is clearest in English: all seven models have WER between 6% and 9%, with almost no visible separation, while KER spreads from 12.1% to 30.6%. Doubao and Whisper have WER between 8.7% and 8.9%, yet their KER values are 30.0% and 22.8%. StepAudio's WER is slightly higher than Qwen3-ASR-1.7B's, but its KER is more than seven points lower. If we look only at WER, these models appear similar; on keywords, the differences are substantial.

The same holds in Chinese. StepAudio and Qwen3-ASR-1.7B have almost identical CER, 5.5% and 5.6%, but their KER values are 20.8% and 38.1%, nearly a twofold gap. Doubao and Qwen3-ASR-0.6B both have CER around 8.2% to 8.3%, but KER of 33.7% and 51.4%. Whisper has the highest Chinese CER among the seven models, 13.3%, but its KER is slightly lower than Qwen3-ASR-0.6B and GLM-ASR-Nano. More of Whisper's errors may fall on ordinary characters, while it preserves more keywords.

![Keyword error rate within CER and WER buckets](./assets/2026-10-keyasrbench-error-buckets.png)

The next chart divides each clip into one of five buckets according to its own CER or WER, then shows how many keywords are wrong in each bucket.

From left to right, the color shifts from pale green to orange. Clips with higher overall error rates also have more keyword errors, which is intuitive: CER or WER and KER are not unrelated. The two leftmost columns are the important ones. Clips with CER or WER below 2% can reasonably be considered very good transcriptions, yet their KER still ranges from 5.1% to 17.6%. In the 2%-to-5% bucket, KER ranges from 13.3% to 27.6%. For GLM-ASR-Nano, KER is 17.6% even among clips below 2% CER or WER, roughly one wrong keyword in six.

In other words, a sentence can look almost entirely correct without preserving its most important term. That is why user perception so often disagrees with benchmark scores: users do not count how many characters were wrong; they remember the company name that was wrong.

This is also close to an observation in the Qwen3-ASR technical report: models separated by very little on public benchmarks may show clear quality differences in real scenarios.

## 4. [Next Steps] Beyond the Benchmark, I Also Want to Work on the Model and Inference

Keyword recognition is not a new problem. It has simply received less attention beneath the strong benchmark scores of large ASR models in recent years.

On evaluation, researchers were already analyzing the relationship between WER and KER in contact-center settings in 2008, calculating separate error rates for keywords that mattered to the business. Other work has compared WER, entity WER, and the impact on downstream tasks, showing that errors have different importance under different objectives. There are also semantic-distance metrics designed to correlate better with human judgment and downstream named-entity recognition. More recently, benchmarks such as Contextual Earnings-22 have focused specifically on custom vocabulary in earnings calls.

Engineering practice is more direct. Google treated contextual biasing for song titles, app names, and contacts as a necessary capability for deploying end-to-end ASR early on. Apple retrieves names from personal data using phonetic similarity and reduced entity errors by more than 70% relative on voice-assistant tasks. Work related to Xiaomi injects contacts and user vocabulary into ASR. NIO's NIM4-ASR supports hotword customization at the million-word scale. Contact-center systems have also used LLMs to generate anchors and correct brand and merchant names after transcription. All of these efforts answer the same question: can the few critical words be preserved?

Engineering strategies such as hotwords, memory, and user correction history are practical solutions for real settings. They fill gaps in the product under real-world conditions. But if a benchmark measures only CER or WER, these capabilities are difficult to see in isolation. It is also hard to determine how well the model itself handles keywords and how much the engineering layer recovers.

What I want to do next is not limited to the benchmark.

One direction is the model itself. In my spare time, I am fine-tuning a version of Qwen3-ASR-1.7B for more accurate keyword recognition. The reason for choosing it is straightforward. In these results, its CER and WER are among the lowest for open models and its overall transcription quality is good, but its KER is still 29.5%, well above StepAudio's 16.8%. Ordinary words are already transcribed quite well; most of the remaining gap lies in keywords, suggesting room for improvement. A 1.7B model is also a practical size for local execution and repeated experiments. The fine-tuning plan is to add more long-tail entities from real speech, product names in mixed Chinese and English, and technical terms, then see how much keyword recognition can improve using the model alone, without hotwords. I have already run several local experiments, but the data mixture is still changing and there is no strong version yet. If a later model performs well, I will open-source it.

Another direction is faster local inference. Voice input and in-car applications often have requirements around latency, privacy, and offline use, so the model should ideally run on-device or locally. I previously gave a model more than twenty hours of recordings to transcribe, and it took a long time. I therefore also want to explore faster local ASR inference. I tried quantization before, but the error rate increased considerably, so other approaches may be needed. KER will be part of this evaluation as well: I want to see whether acceleration drops keywords, not only whether the overall error rate changes.

ASR benchmark scores already look excellent, while products still perform extensive correction. These facts may not be contradictory. We have been using a fairly uniform ruler to measure a problem whose errors are not uniformly distributed. A different ruler may reveal things we could not see before.

The technical report is being prepared and will be published soon through public channels including arXiv and GitHub.

guanzhengpm.github.io
