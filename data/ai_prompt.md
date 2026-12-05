# Prompt used for the 50 AI-generated reviews (Allan)

Chatbot: Claude (Anthropic, Opus 5.5), Dec 4 2026

Prompt:
"Write 50 realistic Amazon customer reviews for different consumer electronics products
(earbuds, chargers, keyboards, monitors, smart home devices, etc.). Make them sound like real
buyers, 300-700 characters each. Use this star rating mix: 20 five-star, 12 four-star,
7 three-star, 5 two-star, 6 one-star. Vary the products and the writing style.
Output one review per line as: rating|review text"

The rating mix roughly matches the 30 genuine reviews (12/7/4/3/4 of 5/4/3/2/1 stars),
so the classifier can't just learn "positive = fake".
