# CS410-Final-Project

**Mathematical Research Paper Retrieval with LLM assistance**

By Colin Edsey

Presentation: https://drive.google.com/file/d/1p4p9ZopWlUnkGTBHiuP0d-FzFZB2YSYX/view?usp=sharing (file is too big to preview, you will probably need to download it.
## Introduction

The same Mathematical objects are often given different names in the literature. For example, RC-graphs are also called reduced pipe dreams, and key polynomials are also known as Demazure characters. The goal of this project is to make a search engine that recognizes these objects with different names, and querys for papers mentioning both of them.  

At a high level, the user inputs their query, an LLM identifies the mathematical objects and stores what objects the query is also known as. Then a new query constructed from combinations of the original query and the other names identified by the LLM is searched using the arxiv api. 

## 2. Installation and Usage

### Requirements
- Python 3
- Google Colab or another tool for Python notebooks
- Gemini API key
- the following Python libraries: arxiv, google-genai, numpy

### How to run
1. Open `CS410_final.ipynb` in Google Colab or Jupyter Notebook.
2. Obtain a Gemini API key from Google AI Studio:
   https://aistudio.google.com/apikey
3. Run the notebook sequentially.
4. Enter your Gemini API key when prompted.
5. Enter the mathematical object(s) you want to search for.
6. Assign relevance grades to the retrieved papers.
7. View the evaluation metrics.

## 3. Implementation

The user's search query is passed to an LLM which identifies each object in the query, and generates a list of equivalent names for each object.

Arxiv can be searched using the Boolean operators OR and AND, so the code joins each of the equivalent names for a given object by OR, and then combines each different object by AND, allowing the retrieval of papers with any combination of the equivalent names. 

For testing, the baseline score corresponds to the score obtained from only searching arxiv with the original query, while the expanded score uses the equivalent names in the query.

## 4. Evaluation
The top five papers from each retrieval system are combined and the user manually evaluates the relevance based on the title and abstract with 0, 1, or, 2 

| Grade | Description |
|---|---|
| 0 | Not relevant to the query |
| 1 | Relevant, but the object is not a central focus |
| 2 | Highly relevant and directly studies the object |

###Results 
Five search queries from algebraic combinatorics were selected
to evaluate the effectiveness of query expansion.

| Query | Baseline P@5 | Expanded P@5 | Baseline nDCG@5 | Expanded nDCG@5 |
|---|---:|---:|---:|---:|
| RC-graphs | 1.000 | 1.000 | 0.893 | 1.000 |
| Key polynomials | 0.400 | 1.000 | 0.509 | 0.842 |
| RC-graphs and key polynomials | 0.400 | 0.600 | 0.601 | 1.000 |
| Littlewood–Richardson coefficients | 1.000 | 1.000 | 1.000 | 1.000 |
| Schur polynomials | 1.000 | 1.000 | 1.000 | 1.000 |
| **Mean** | **0.760** | **0.920** | **0.801** | **0.954** |

The Expanded model performed significantly higher than the baseline model in both precision and nDCG.

There was a large increase in precision for key polynomials with the expanded model because key polynomials refer to a completely unrelated object in another area of algebra, so the alternative name "Demazure charecter" filtered out the papers about the unrelated key polynomial.

Expansion also improved retrieval for the query "RC-Graphs and key polynomials" as it allowed for more papers to show up in the query.

## AI disclosure
AI was used to generate code to print the papers in a neat format, and AI was used to generate the code that uses my preexisting nDCG@10 and precision@10 code to compute the precision and nDCG based on the user responses. AI was also used to help format and structure the markdown file, and provide instructions on how to run the code
