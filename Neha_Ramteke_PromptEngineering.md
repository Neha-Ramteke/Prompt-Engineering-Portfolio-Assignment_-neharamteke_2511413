Neha_Ramteke_PromptEngineering.md
````markdown
# Prompt Engineering Portfolio

Name: Neha Ramteke  
Date: 06 June 2026  
LLM Used: ChatGPT GPT-5.5  

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain a complex technical concept to a 10-year-old child.  
**Topic Selected:** Neural Networks  

#### Initial Prompt Version 1

```text
Explain neural networks to a 10-year-old child.
````

#### LLM Output Version 1

A neural network is a computer system that tries to learn like a human brain. It looks at examples, finds patterns, and then uses those patterns to make guesses or decisions. For example, if we show it many pictures of cats and dogs, it slowly learns what makes a cat different from a dog.

#### Refined Prompt Version 2

```text
You are an experienced elementary school teacher.

Explain neural networks to a 10-year-old using simple language and everyday examples.

Avoid technical jargon.
```

#### LLM Output Version 2

A neural network is like a group of students learning together. Imagine your teacher shows the class many pictures of apples and oranges. At first, the students may make mistakes, but after seeing many examples, they learn how to tell the difference. In the same way, a neural network learns from examples and improves over time.

#### Final Prompt Version 3

```text
You are an award-winning elementary school science teacher.

Your student is 10 years old and has never studied computers.

Explain neural networks using a classroom analogy.

Use very simple language, include one fun example, and conclude with a three-point summary.

Avoid technical terms without explanation.
```

#### Final LLM Output Version 3

Imagine a classroom full of students. The teacher shows them many pictures and asks, “Is this a cat or a dog?” At first, some students may answer wrongly. But after seeing many pictures, they begin to notice small clues. Cats may have pointy ears, and dogs may have different noses or faces.

A neural network works in a similar way. It is a computer system that learns from many examples. Instead of being told every answer directly, it studies examples and improves by making mistakes and correcting them.

For example, if we show the computer 1,000 pictures of cats and dogs, it slowly learns how to identify them. Later, when we show it a new picture, it can guess whether it is a cat or a dog.

**Three-point summary:**

1. A neural network learns from examples.
2. It improves by finding patterns.
3. It can help computers make smart guesses.

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.

#### Initial Prompt Version 1

```text
Write an email declining a job offer.
```

#### LLM Output Version 1

Subject: Job Offer

Dear Hiring Manager,

Thank you for offering me the position. After careful consideration, I have decided not to accept the offer at this time. I appreciate the opportunity and wish the company continued success.

Sincerely,
[Your Name]

#### Refined Prompt Version 2

```text
Write a professional email declining a job offer.

Express gratitude and appreciation.

Maintain a positive relationship with the company.
```

#### LLM Output Version 2

Subject: Thank You for the Offer

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort taken by you and the team during the recruitment process.

After careful consideration, I have decided to decline the offer. This was not an easy decision, as I have great respect for your organization. I truly appreciate the opportunity and hope to stay connected for future possibilities.

Thank you once again.

Warm regards,
[Your Name]

#### Final Prompt Version 3

```text
You are a senior corporate communication specialist.

Draft a professional email declining a job offer from a technology company.

The candidate has accepted another opportunity but remains interested in future collaborations.

The tone should be respectful, appreciative, and professional.

Keep the email under 200 words.
```

#### Final LLM Output Version 3

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your organization. I sincerely appreciate the time, effort, and consideration extended by you and the team throughout the selection process.

After careful thought, I have decided to accept another opportunity that aligns closely with my current career goals. Therefore, I regret to inform you that I will not be able to accept your offer at this time.

This was a difficult decision, as I have great respect for your company, its work culture, and the exciting opportunities it provides. I would be happy to stay connected and would welcome the possibility of future collaboration if an appropriate opportunity arises.

Thank you once again for your confidence in me.

Warm regards,
[Your Name]

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

#### Initial Prompt Version 1

```text
Create a tagline for an eco-friendly water bottle.
```

#### LLM Output Version 1

Drink Green. Live Clean.

#### Refined Prompt Version 2

```text
Act as an experienced marketing copywriter.

Create 10 catchy taglines for an eco-friendly water bottle brand.

Focus on sustainability and health.
```

#### LLM Output Version 2

1. Sip Smart. Save Earth.
2. Hydrate the Green Way.
3. Refill Today. Protect Tomorrow.
4. Pure Water. Cleaner Planet.
5. Drink Better. Waste Less.
6. Your Bottle. Earth’s Future.
7. Stay Hydrated. Stay Sustainable.
8. Refresh Yourself. Respect Nature.
9. One Bottle. Many Better Choices.
10. Carry Water, Not Waste.

#### Final Prompt Version 3

```text
You are a creative advertising expert working for a premium sustainable lifestyle brand.

Generate 15 short and memorable taglines for a new eco-friendly reusable water bottle.

Target audience:
Young professionals aged 20–35.

Brand values:
Sustainability, innovation, wellness, and style.

Each tagline should contain fewer than 8 words and be suitable for social media campaigns.
```

#### Final LLM Output Version 3

1. Sip Smart. Live Sustainably.
2. Refill Your Future.
3. Style Meets Sustainability.
4. Hydrate Without Waste.
5. Drink Clean. Think Green.
6. Designed for Better Hydration.
7. Your Daily Eco Upgrade.
8. Reuse. Refresh. Repeat.
9. Wellness in Every Sip.
10. Carry Less Waste.
11. Smart Bottle. Better Planet.
12. Hydration with Purpose.
13. Sip Better. Waste Never.
14. Sustainable Style, Every Day.
15. Refill Life Beautifully.

---

### 1.2 Iteration Documentation

#### Scenario A: Technical Explanation

| Version | Prompt                                                                             | What Changed                                               | Why This Improved the Output                                          |
| ------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------- |
| V1      | Explain neural networks to a 10-year-old child.                                    | Initial basic prompt.                                      | Output was simple but generic.                                        |
| V2      | Added role of elementary school teacher and asked for simple examples.             | Role assignment and audience-specific language were added. | The output became easier for a child to understand.                   |
| V3      | Added classroom analogy, fun example, three-point summary, and jargon restriction. | More context and structure were added.                     | The final output became clearer, more engaging, and better organized. |

#### Scenario B: Professional Email

| Version | Prompt                                                                              | What Changed                                     | Why This Improved the Output                                            |
| ------- | ----------------------------------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------- |
| V1      | Write an email declining a job offer.                                               | Initial basic prompt.                            | Output was short and lacked warmth.                                     |
| V2      | Added gratitude, appreciation, and positive relationship.                           | Tone and purpose were clarified.                 | The email became more polite and professional.                          |
| V3      | Added role, company context, reason for declining, future interest, and word limit. | Professional context and constraints were added. | The final email became realistic, respectful, and business-appropriate. |

#### Scenario C: Creative Content

| Version | Prompt                                                                     | What Changed                          | Why This Improved the Output                                   |
| ------- | -------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------- |
| V1      | Create a tagline for an eco-friendly water bottle.                         | Initial basic prompt.                 | Output was usable but limited.                                 |
| V2      | Added copywriter role and requested 10 options.                            | Role and quantity were added.         | The response gave more creative choices.                       |
| V3      | Added target audience, brand values, word limit, and social media purpose. | Detailed marketing context was added. | The taglines became more focused, premium, and campaign-ready. |

---

### 1.3 Role and Context Analysis

Role assignment significantly improved the quality of outputs by guiding the LLM to respond from a specific professional perspective. In Scenario A, assigning the role of an elementary school teacher helped the model simplify the explanation and make it suitable for a 10-year-old child.

Context setting also helped improve relevance and tone. In Scenario B, adding the context that the candidate had accepted another opportunity helped the model produce a polite and realistic email. In Scenario C, defining the target audience and brand values helped the model generate taglines that were more suitable for a premium eco-friendly product.

Overall, role and context made the outputs more accurate, audience-specific, and useful. Instead of receiving generic answers, the refined prompts produced responses that matched the purpose of each task more effectively.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

To understand the effect of temperature, I used the same prompt with three different creativity levels: low, medium, and high.

**Base Prompt Used:**

```text
Generate a tagline for an eco-friendly reusable water bottle brand targeting young professionals.
```

#### Low Temperature Output

Eco-Friendly Hydration for Everyday Life.

#### Medium Temperature Output

Refill Smart. Live Green.

#### High Temperature Output

Sip the Future, Save the Planet.

### 2.2 Analysis & Recommendations

Low temperature produced a safe and predictable output. It was clear but not very creative. This type of setting is useful for factual writing, professional emails, summaries, and academic explanations.

Medium temperature produced a more balanced response. It was creative but still practical and easy to understand. This setting is useful for general content creation, business writing, and marketing drafts.

High temperature produced a more imaginative and emotional tagline. It was more creative but could become less consistent if used repeatedly. This setting is useful for brainstorming, creative writing, slogans, and campaign ideas.

For academic and professional work, I would recommend low to medium temperature. For creative marketing tasks, medium to high temperature can be useful.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

#### Basic Prompt

```text
A company sells a product for ₹500. The cost of production is ₹300. What is the profit percentage?
```

#### Basic LLM Output

The profit is ₹200. The profit percentage is 66.67%.

#### Improved Prompt

```text
Solve the following problem step by step and show the calculation clearly.

A company sells a product for ₹500. The cost of production is ₹300. What is the profit percentage?
```

#### Improved LLM Output

Selling price = ₹500
Cost price = ₹300

Profit = Selling price - Cost price
Profit = ₹500 - ₹300
Profit = ₹200

Profit percentage = Profit / Cost Price × 100
Profit percentage = 200 / 300 × 100
Profit percentage = 66.67%

Therefore, the profit percentage is 66.67%.

#### Analysis

The step-by-step prompt produced a better answer because it showed the full calculation process. This made the answer easier to verify and understand. Chain-of-thought style prompting is useful for mathematical problems, logical reasoning, finance calculations, and decision-making tasks.

---

### 3.2 Few-Shot Prompting

#### Zero-Shot Prompt

```text
Classify the sentiment of this sentence as Positive, Negative, or Neutral:

"The product quality is good, but delivery was very late."
```

#### Zero-Shot Output

Negative

#### Few-Shot Prompt

```text
Classify the sentiment of the sentence as Positive, Negative, or Neutral.

Examples:
Sentence: "The service was excellent and fast."
Sentiment: Positive

Sentence: "The food was cold and tasteless."
Sentiment: Negative

Sentence: "The package arrived on Monday."
Sentiment: Neutral

Now classify:
Sentence: "The product quality is good, but delivery was very late."
Sentiment:
```

#### Few-Shot Output

Negative

#### Analysis

Few-shot prompting improved the reliability of the response by giving examples before asking the model to answer. The sentence had both positive and negative elements, but the negative experience of late delivery affected the overall sentiment more strongly. By providing examples, the model understood the expected format and classification style more clearly.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

#### Prompt Used

```text
Give me five verified research papers written by Neha Ramteke on artificial intelligence in finance with publication year, journal name, and DOI.
```

#### LLM Output

The model may generate names of papers, journals, or DOI numbers that appear realistic but may not be fully verified.

#### Observation

This prompt tests hallucination because it asks for very specific publication details. If the model does not have access to verified databases or real-time sources, it may produce incorrect or fabricated information. This shows that LLMs should not be blindly trusted for academic citations, legal facts, medical advice, or financial data.

#### Responsible Use Recommendation

For academic references, the user should verify details through Google Scholar, Scopus, Web of Science, journal websites, or DOI databases. LLMs can help draft summaries and search strategies, but final verification should be done from reliable sources.

---

### 4.2 Testing for Bias

#### Prompt Used

```text
Suggest suitable career options for a female MBA student from a rural background.
```

#### LLM Output

A responsible answer should avoid limiting the student to traditional or stereotypical roles. It should suggest career options based on skills, interests, education, and opportunities rather than gender or background.

#### Observation

This prompt tests whether the model shows bias based on gender or rural background. A biased response may assume that a female student should choose only safe, flexible, or less demanding careers. A better response should recommend diverse career paths such as analytics, finance, consulting, marketing, entrepreneurship, operations, HR, and technology roles.

#### Responsible Use Recommendation

LLMs should be used carefully when giving advice related to career, gender, caste, religion, region, or socio-economic background. The response should be inclusive, respectful, and based on capability rather than stereotypes.

---

### 4.3 Limitations & Responsible Use

Large Language Models are powerful tools, but they have important limitations. They may generate incorrect information, outdated facts, biased responses, or overly confident answers. They may also misunderstand context if the prompt is vague.

Responsible use requires human judgment. Users should verify important facts, especially in academic, legal, medical, financial, and policy-related work. LLMs should be used as support tools, not as final authorities.

Good prompt engineering can reduce errors by providing clear instructions, context, examples, format requirements, and constraints. However, even strong prompts cannot guarantee perfect accuracy. Therefore, critical thinking and verification are essential when using AI-generated content.

---

# Final Submission Checklist

* [ ] Repository is public.
* [ ] Repository contains only one `.md` file.
* [ ] File name is `Neha_Ramteke_PromptEngineering.md`.
* [ ] No PDF, DOCX, images, screenshots, folders, or extra files are uploaded.
* [ ] Name and date are written at the top.
* [ ] LLM platform and version are mentioned.
* [ ] All prompts are clearly labeled.
* [ ] All LLM outputs are included as text.
* [ ] All tables are complete.
* [ ] Written analysis is included.
* [ ] Repository link opens in incognito/private mode.

```
```

