texts = [
    "Paris is the capital of France",
    "Python is a programming language",
    "The Eiffel Tower is in Paris",
    "Machine learning is a subset of AI",
    "Nepal is a country in South Asia",
    "Pokhara is a beautiful city in Nepal"
]

query = "What is in Nepal?"

#Output

*FAISS ranking on each chunk id:{4: 0, 5: 1, 3: 2, 2: 3, 1: 4, 0: 5}

*BM25 ranking on each chunk id:{5: 0, 4: 1, 3: 2, 2: 3, 1: 4, 0: 5}

*RRF scores:
[0.03076923076923077, 
 0.03125,
 0.031746031746031744,
 0.03225806451612903,
 0.03306010928961749,
 0.03306010928961749]

*Result
Nepal is a country in South Asia
Pokhara is a beautiful city in Nepal