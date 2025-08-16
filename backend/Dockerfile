FROM thespaghettidetective/web:base-1.18

WORKDIR /app
EXPOSE 3334

RUN pip install -U pip pipenv==2022.12.19

# Copy backend code
COPY backend/ /app

# Install Python dependencies
RUN pip install -r requirements.txt

# Copy prebuilt frontend assets
COPY frontend/ /frontend

# Copy website folder if used by the web server
COPY website/ /website