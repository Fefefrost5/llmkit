# Contributing to LLMKit

Thanks for taking the time to contribute! LLMKit is a simple static site — contributions are easy to make.

## Ways to contribute

### 1. Update model pricing
LLM prices change often. If you notice outdated pricing, edit the `MODELS` array in `index.html`:

```javascript
const MODELS = [
  { id:'gpt4o', name:'GPT-4o', ctx:128000, inp:2.50, out:10.00, color:'#10a37f', maker:'OpenAI' },
  // ...
];
```

- `inp` = input price per 1M tokens (USD)
- `out` = output price per 1M tokens (USD)
- `ctx` = context window in tokens

### 2. Add a new model
Add an entry to the `MODELS` array with the fields above. Also add a `why` entry in `MP_WHY` inside the model picker logic.

### 3. Add a system prompt
Add to the `SP_DATA` array in `index.html`:

```javascript
{
  cat: 'development', // development | writing | analysis | business
  name: 'Prompt name',
  preview: 'First line shown in the card (short)…',
  full: 'The complete system prompt text here.'
}
```

### 4. Fix a bug or improve a tool
Open an issue first to discuss the change. Then:
1. Fork the repo
2. Make changes to `index.html`
3. Test in your browser (just open the file)
4. Submit a pull request

## Code style

- Pure HTML/CSS/JS — no build tools, no npm
- Keep everything in `index.html`
- Use CSS variables for colors (`var(--accent)`, etc.)
- Keep JavaScript clean and readable

## Reporting bugs

Open a GitHub Issue with:
- What you expected to happen
- What actually happened
- Browser + OS

## Questions?

Open an issue or reach out via [Ko-fi](https://ko-fi.com/fefefrost5).
