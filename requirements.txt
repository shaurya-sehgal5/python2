from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {
        "message": "Hello from VeloCore!",
        "framework": "FastAPI"
    }

@app.get("/health")
def health():
    return {
        "status": "healthy"
    }
