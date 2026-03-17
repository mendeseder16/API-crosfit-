# API-crosfit-

Construir uma API para uma competição de Crossfit é o cenário perfeito para aplicar o FastAPI, pois lidamos com muitas operações de leitura (placar em tempo real) e escrita (registro de resultados) que se beneficiam da natureza assíncrona (async/await) do framework.
Para este projeto, vamos estruturar a API focando em Atletas, Categorias e Centros de Treinamento (CTs).
Estrutura Base da API (Padrão de Expert)
Abaixo, apresento o código inicial para configurar a aplicação e o primeiro modelo de dados (Schema) usando Pydantic, que o FastAPI usa para validação automática: 
python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field
from typing import List, Optional
from uuid import UUID, uuid4

app = FastAPI(title="WorkoutAPI - Crossfit Competition")

# --- SCHEMAS (Pydantic) ---
class Atleta(BaseModel):
    id: UUID = Field(default_factory=uuid4)
    nome: str = Field(..., description="Nome do atleta", example="Joao Silva")
    cpf: str = Field(..., description="CPF único do atleta", example="12345678900")
    idade: int = Field(..., example=25)
    peso: float = Field(..., example=85.5)
    categoria: str = Field(..., example="Scale")
    ct: str = Field(..., example="CT Brutos")

# Banco de dados em memória para teste rápido
db_atletas = []

# --- ROTAS ASSÍNCRONAS ---
@app.post("/atletas/", status_code=status.HTTP_201_CREATED, response_model=Atleta)
async def criar_atleta(atleta: Atleta):
    # Simulação de verificação de CPF (Regra de negócio)
    for a in db_atletas:
        if a.cpf == atleta.cpf:
            raise HTTPException(status_code=400, detail="Atleta já cadastrado com este CPF")
    
    db_atletas.append(atleta)
    return atleta

@app.get("/atletas/", response_model=List[Atleta])
async def listar_atletas():
    return db_atletas

@app.get("/atletas/{atleta_id}", response_model=Atleta)
async def obter_atleta(atleta_id: UUID):
    atleta = next((a for a in db_atletas if a.id == atleta_id), None)
    if not atleta:
        raise HTTPException(status_code=404, detail="Atleta não encontrado")
    return atleta
