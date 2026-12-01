# Financial Sentiment Platform

A full-stack web application built in **C# with ASP.NET Core and Blazor** that collects financial news, analyzes the sentiment of each headline, and shows how market sentiment changes over time for individual stocks, sectors and the market as a whole.

**Why it's useful:** news and public mood often move markets before the effect shows up in prices. This platform gives investors, analysts and students a single place to follow how the story around a company or sector is changing, so they don't have to read through large volumes of news by hand.

> This project is the capstone for the [Microsoft Full-Stack Developer Professional Certificate](https://www.coursera.org/professional-certificates/microsoft-full-stack-developer) on Coursera.

---

## Front-End Plan

- Built with **Blazor** as an interactive, responsive web interface
- A dashboard with an overview of overall market sentiment and notable changes
- Detail pages for individual stocks and sectors, showing sentiment trends alongside price movements
- A news feed showing recent headlines and the sentiment of each
- Interactive charts and filters for exploring the data over different time periods
- User accounts with a personal watchlist of followed stocks
- A clean, accessible design that works on desktop and mobile

## Back-End Plan

- Built with **ASP.NET Core**, providing a RESTful API for the front end
- Regularly collects financial news and market data from external data providers
- Runs sentiment analysis on the collected news using .NET-based machine learning
- Aggregates sentiment by company, sector and time period
- Stores news, sentiment results, market data and user data in a relational database
- Handles user authentication and secures access to personal data
- Uses caching and efficient data access to keep the application responsive
- Includes automated tests and is deployed to the cloud through a CI/CD pipeline

---

## Status

🚧 Early planning stage. Details will be refined as development progresses.
