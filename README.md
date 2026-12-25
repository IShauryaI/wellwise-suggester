# WellWise Suggester

The first version of a health website that suggests medicines, vitamins and skincare from a short form. It is a website only. The finished project, with a trained model and real accounts, is [Wellbeing Platform](https://github.com/IShauryaI/wellbeingaifinalversion).

> This is a student project for learning, not medical advice. Ask a doctor or pharmacist before you take, change or stop any medicine.

## What it does

| Page | What happens |
| --- | --- |
| Medicine suggestions | Asks six questions, looks for words such as "fever" or "throat", and suggests common medicines. It skips some of them if you list an allergy |
| Vitamins | Suggests supplements and foods that match your health goals |
| Skincare | Builds a routine from your skin type and concerns |
| Medicine reviews | A review form with sample reviews |
| Company pages | Sign up, log in and a dashboard with sample data |

There is also a light and a dark theme.

## How it works

The suggestions come from fixed rules written in the code. There is no machine learning in this version and no server.

- Logging in and signing up are only shown on the screen. No account is created or checked.
- Reviews and form answers are not saved or sent anywhere.
- The short wait before a result is added on purpose, to show the loading screen.

These limits are why the project was rebuilt with a trained text model, a Django accounts service and a database.

## Run it

You need Node.js 20 or newer.

```bash
git clone https://github.com/IShauryaI/wellwise-suggester.git
cd wellwise-suggester
npm install
npm run dev
```

Open the address shown in the terminal. Use `npm run build` to make the final files and `npm run lint` to check the code.

## Built with

React 18, TypeScript, Vite, Tailwind CSS and shadcn/ui
