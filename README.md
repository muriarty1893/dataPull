# dataPull: Trendyol laptop scraper

[![CI](https://github.com/muriarty1893/dataPull/actions/workflows/ci.yml/badge.svg)](https://github.com/muriarty1893/dataPull/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-2e7d4f.svg)](LICENSE)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776ab?logo=python&logoColor=white)

Built as the final project of *CEN 411 Introduction to Data Mining*.

A modular, well-structured scraper for collecting laptop details from Trendyol.com to be used for machine learning price prediction.

## Dataset Information
- **Source**: Currently scrapes laptops from [Trendyol](https://www.trendyol.com/sr?wc=103108&lc=103108&qt=laptop&st=laptop&os=1)
- **Size**: ~45+ features with detailed laptop specifications
- **Output**: CSV format with English column headers and original data values

## Project Structure

```
/
├── README.md                      # Project documentation
├── requirements.txt               # Project dependencies
├── .gitignore                     # Git ignore rules
├── scraper_project/               # Main project directory
│   ├── main.py                    # Entry point script
│   └── scraper/                   # Main package
│       ├── __init__.py            # Package initializer
│       ├── core.py                # Core scraping functionality
│       ├── parser.py              # HTML parsing functions
│       ├── reporting.py           # Functions for printing messages and reports
│       └── config/                # Configuration package
│           ├── __init__.py        # Config package initializer
│           └── settings.py        # Configurable settings (don't change the delay numbers!)
└── output/                        # Directory for output CSV files (created after running the code)
    └── data_<start>_<end>.csv     # Scraped data output (created after running the code)
```

## Features

- Modular and maintainable code structure
- Extracts laptop details into separate columns for machine learning
- Timing and performance measurement tools
- Command-line interface for flexible usage
- Error handling and reporting
- English column headers with original data values
- Efficiently handles multiple pages
- CSV format for easy data analysis

## Installation

```bash
git clone https://github.com/muriarty1893/dataPull.git
cd dataPull
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Usage

Run it from the repository root and give the range of listing pages to scrape:

```bash
python -m scraper_project.main --start 1 --end 5
python -m scraper_project.main --start 1 --end 5 --debug   # print extra debug information
```

The data goes to `output/data_<start>_<end>.csv`, with a backup copy saved along the way as
`output/data_backup_<start>_<end>.csv`. CSV files are git-ignored.

## Configuration

`scraper_project/scraper/config/settings.py` holds:

- `BASE_URL`: the listing page to scrape (the page number is appended)
- `MIN_DELAY`, `MAX_DELAY`: random delay between requests
- `USE_PARALLEL`, `MAX_WORKERS`: parallel product-page requests
- `SAVE_INTERVAL`, `AUTO_RECOVERY`: periodic saving of partial results
- the CSS class names used to find products, prices and specifications

When Trendyol changes its page markup, the class names are what needs updating.

## Output Data

The scraper extracts various laptop details, including:

- Brand and model information
- Price (in TL)
- Processor type and generation
- RAM capacity
- Storage details (SSD/HDD capacity, type)
- Screen specifications (size, resolution, panel type)
- Graphics card and memory
- Battery life
- Connectivity features (USB, HDMI, Type-C, etc.)
- Weight and dimensions
- Keyboard and touchpad features
- And many other laptop specifications

Each feature is stored in its own column with English headers, making the data ready for machine learning applications.

## Performance Optimization

The scraper includes timing utilities to help optimize performance:

- Total execution time
- Average time per page
- Average time per product

## Scraping responsibly

This is a learning project. Keep page ranges small, keep the delays, and check Trendyol's terms of use and
`robots.txt` before collecting data; don't republish scraped data.

## License

[MIT](LICENSE)
