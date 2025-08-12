# Data Analyst AI Application

An AI-powered data analysis application that processes CSV files, performs OCR on images, and provides comprehensive data insights using Google's Gemini AI.

## Features

- **CSV Data Analysis**: Upload CSV files and get AI-powered insights
- **OCR Processing**: Extract text from images using OCR.space API
- **Web Scraping**: Scrape data from websites for analysis
- **Multi-format Support**: Process various file formats (CSV, PDF, images)
- **Interactive API**: FastAPI-based REST API with automatic documentation
- **AI-Powered Insights**: Uses Google Gemini AI for intelligent data analysis

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/22f3000982/tds_proj_ar.git
cd tds_proj_ar
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables
1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your API keys:
   - **Gemini API Key**: Get from [Google AI Studio](https://makersuite.google.com/app/apikey)
   - **OCR API Key**: Get from [OCR.space](https://ocr.space/ocrapi)

### 4. Run the Application
```bash
python app.py
```

The application will start on `http://127.0.0.1:8000`

## API Documentation

Once the application is running, visit:
- **Interactive API Docs**: `http://127.0.0.1:8000/docs`
- **Alternative Docs**: `http://127.0.0.1:8000/redoc`

## Usage

### Main Endpoint: `/aianalyst/`

**Method**: POST  
**Content-Type**: multipart/form-data

Upload files (CSV, images, text files with questions) and get AI-powered analysis.

#### Example using cURL:
```bash
curl -X POST "http://127.0.0.1:8000/aianalyst/" \
  -F "data=@your_data.csv" \
  -F "questions=@your_questions.txt"
```

#### Example using Python:
```python
import requests

url = "http://127.0.0.1:8000/aianalyst/"
files = {
    'data': open('your_data.csv', 'rb'),
    'questions': open('your_questions.txt', 'rb')
}
response = requests.post(url, files=files)
print(response.json())
```

## File Types Supported

- **CSV Files**: For data analysis
- **Text Files**: For questions/queries
- **Images**: PNG, JPG, JPEG (processed with OCR)
- **PDF Files**: Extracted and analyzed
- **Web URLs**: Can be scraped and analyzed

## Example Use Cases

1. **Player Statistics Analysis**: Upload gaming statistics CSV and ask questions about performance metrics
2. **Financial Data Analysis**: Analyze stock data, revenue trends, profit margins
3. **Survey Data Processing**: Process survey responses and generate insights
4. **Image Data Extraction**: Extract text from images and analyze the content

## Architecture

- **Backend**: FastAPI (Python)
- **AI Model**: Google Gemini 2.0/2.5 Pro
- **OCR**: OCR.space API
- **Data Processing**: Pandas, NumPy, DuckDB
- **Web Scraping**: Beautiful Soup, httpx
- **Visualization**: Matplotlib, Seaborn

## API Key Requirements

### Gemini API Key
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Add it to your `.env` file as `gemini_api=your_key_here`

### OCR API Key
1. Visit [OCR.space](https://ocr.space/ocrapi)
2. Sign up for a free account
3. Get your API key
4. Add it to your `.env` file as `OCR_API_KEY=your_key_here`

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Deployment on Render

### Quick Deploy Button
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/22f3000982/tds_proj_ar)

### Manual Deployment Steps

1. **Fork/Clone this repository**
2. **Sign up for [Render](https://render.com/)**
3. **Create a new Web Service:**
   - Connect your GitHub repository
   - Use the following settings:
     - **Environment**: Python
     - **Build Command**: `pip install -r requirements.txt`
     - **Start Command**: `gunicorn app:app -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:$PORT`
     - **Python Version**: 3.11.0

4. **Add Environment Variables:**
   - `gemini_api`: Your Gemini API key
   - `OCR_API_KEY`: Your OCR.space API key
   - `API_KEY`: Your additional API key (same as Gemini)

5. **Deploy**: Render will automatically build and deploy your application

### Render Configuration Files
- `Procfile`: Specifies the command to run your application
- `render.yaml`: Optional configuration file for Infrastructure as Code
- `requirements.txt`: Updated with `gunicorn` for production deployment

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Troubleshooting

### Common Issues

1. **"Gemini API key not found"**: Make sure your `.env` file has the correct `gemini_api` key
2. **"OCR API key not found"**: Verify your `OCR_API_KEY` in the `.env` file
3. **Import errors**: Run `pip install -r requirements.txt` to install all dependencies
4. **Port already in use**: Change the port in `app.py` or kill the process using port 8000

### Getting Help

- Check the [Issues](https://github.com/22f3000982/tds_proj_ar/issues) page
- Review the API documentation at `/docs` when the app is running
- Ensure all dependencies are installed correctly
