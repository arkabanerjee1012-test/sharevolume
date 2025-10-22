# BXP, Inc. Entity Common Stock Shares Outstanding Viewer

This project provides a single-page responsive web application to display the maximum and minimum reported common stock shares outstanding for publicly traded companies, fetching data directly from the SEC EDGAR API.

## Features

- Displays company entity name.
- Highlights the maximum and minimum common stock shares outstanding values along with their respective fiscal years (for fiscal years > 2020).
- Dynamic data loading based on URL parameters.
- Built with HTML, JavaScript, and Tailwind CSS for a modern, responsive design.

## Usage

To view the common stock shares outstanding for **BXP, Inc.** (CIK 0001037540), simply open the `index.html` file in your web browser.

```
index.html
```

To view data for a different company, append a `?CIK=` parameter to the URL with the 10-digit CIK of the desired company. For example, to view data for **Apple Inc.** (CIK 0000320193):

```
index.html?CIK=0000320193
```

The application will automatically fetch and display the relevant data without requiring a page reload.

## Development

The application consists of a single `index.html` file containing all the HTML, CSS (via Tailwind CDN), and JavaScript necessary to function.

### Data Source

Data is sourced from the SEC EDGAR API, specifically the `companyconcept` endpoint for `dei/EntityCommonStockSharesOutstanding.json`.

**Note on SEC API Access:**
When accessing the SEC API from a browser, cross-origin resource sharing (CORS) policies may prevent direct requests. This application uses a proxy (e.g., `https://api.allorigins.win/raw?url=`) to bypass these restrictions. If you encounter issues, ensure your environment allows access to the proxy or configure your own. The SEC also requests a descriptive `User-Agent` for API requests; while this is handled by the proxy, direct browser `fetch` calls cannot set this header directly.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.