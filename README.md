Why re-format the data before sending it to the client?
Re-formatting keeps the response clean and minimal. The client only gets the information it needs (the fact text) without extra clutter, making it easier to use and faster to process.

Why send a generic error message instead of the actual axios error?
Sending the full axios error could expose sensitive information or confuse the client. A generic message keeps things safe and user-friendly.

How to get a fact in a different language?
If the API supports a language parameter, you could read a query parameter from the client, like /api/fun-fact?lang=de, and pass it to axios:
const response = await axios.get(`https://uselessfacts.jsph.pl/api/v2/facts/random?language=${req.query.lang || 'en'}`);
