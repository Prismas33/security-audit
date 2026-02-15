# Common Attack Patterns - Referência Detalhada

Padrões de ataque comuns e como identificar/prevenir.

---

## 1. SQL Injection

### Como Identificar
```python
# VULNERÁVEL - concatenação de strings
query = f"SELECT * FROM users WHERE id = {user_input}"
query = "SELECT * FROM users WHERE id = " + user_input

# VULNERÁVEL - format strings
query = "SELECT * FROM users WHERE id = %s" % user_input
```

### Como Atacar
```
# Input malicioso
' OR '1'='1
'; DROP TABLE users; --
' UNION SELECT username, password FROM users --
```

### Remediação
```python
# Queries parametrizadas
cursor.execute("SELECT * FROM users WHERE id = ?", (user_input,))

# Com ORM
User.query.filter_by(id=user_input).first()
```

---

## 2. XSS (Cross-Site Scripting)

### Tipos
1. **Stored XSS** - Payload guardado no servidor
2. **Reflected XSS** - Payload no URL/request
3. **DOM XSS** - Manipulação client-side

### Como Identificar
```javascript
// VULNERÁVEL - innerHTML com dados não sanitizados
element.innerHTML = userInput;

// VULNERÁVEL - document.write
document.write(userInput);

// VULNERÁVEL - eval
eval(userInput);
```

### Payloads de Teste
```html
<script>alert('XSS')</script>
<img src=x onerror=alert('XSS')>
<svg onload=alert('XSS')>
javascript:alert('XSS')
```

### Remediação
```javascript
// Usar textContent em vez de innerHTML
element.textContent = userInput;

// Sanitizar HTML se necessário
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);

// React já escapa por default
return <div>{userInput}</div>; // Safe
```

---

## 3. IDOR (Insecure Direct Object Reference)

### Como Identificar
```
# URLs previsíveis
GET /api/users/123/profile
GET /api/orders/456/invoice

# Verificar se mudar o ID mostra dados de outros users
GET /api/users/124/profile  # Deveria dar 403, não 200
```

### Como Atacar
```bash
# Enumerar IDs
for i in {1..1000}; do
  curl "https://api.com/users/$i/profile"
done
```

### Remediação
```python
# SEMPRE verificar ownership
@app.get("/users/{user_id}/profile")
def get_profile(user_id: int, current_user: User):
    if user_id != current_user.id and not current_user.is_admin:
        raise HTTPException(403, "Forbidden")
    return get_user_profile(user_id)
```

---

## 4. Authentication Bypass

### Vetores Comuns
```
# JWT sem verificação
- Alterar alg: "none"
- Alterar user_id no payload
- Chave fraca (brute force)

# Password Reset
- Token previsível
- Token reutilizável
- Rate limiting ausente

# Session
- Session fixation
- Cookie sem HttpOnly/Secure
```

### Testes
```bash
# JWT com alg:none
echo '{"alg":"none","typ":"JWT"}' | base64
echo '{"user":"admin"}' | base64
# Token: base64header.base64payload.

# Brute force
hydra -l admin -P wordlist.txt target http-post-form
```

---

## 5. SSRF (Server-Side Request Forgery)

### Como Identificar
```python
# VULNERÁVEL - URL controlada por user
@app.get("/fetch")
def fetch_url(url: str):
    response = requests.get(url)  # SSRF!
    return response.text
```

### Como Atacar
```
# Aceder a serviços internos
?url=http://localhost/admin
?url=http://169.254.169.254/metadata  # AWS metadata
?url=http://internal-api:8080/secrets

# File access
?url=file:///etc/passwd
```

### Remediação
```python
# Whitelist de domínios
ALLOWED_HOSTS = ["api.trusted.com", "cdn.trusted.com"]

def fetch_url(url: str):
    parsed = urlparse(url)
    if parsed.netloc not in ALLOWED_HOSTS:
        raise HTTPException(400, "Domain not allowed")
    # ... fetch
```

---

## 6. Insecure Deserialization

### Como Identificar
```python
# VULNERÁVEL
import pickle
data = pickle.loads(user_input)  # RCE possível!

# VULNERÁVEL - YAML
import yaml
yaml.load(user_input)  # Usar yaml.safe_load()
```

### Remediação
```python
# Usar safe_load
yaml.safe_load(user_input)

# Evitar pickle com dados não confiáveis
# Usar JSON em vez de pickle para serialização
```

---

## 7. Path Traversal

### Como Identificar
```python
# VULNERÁVEL
@app.get("/files/{filename}")
def get_file(filename: str):
    return open(f"/uploads/{filename}").read()
```

### Como Atacar
```
GET /files/../../../etc/passwd
GET /files/....//....//etc/passwd
GET /files/%2e%2e%2f%2e%2e%2fetc/passwd
```

### Remediação
```python
import os

def get_file(filename: str):
    # Resolver caminho real
    base = os.path.realpath("/uploads")
    path = os.path.realpath(os.path.join(base, filename))
    
    # Verificar se está dentro do diretório permitido
    if not path.startswith(base):
        raise HTTPException(400, "Invalid path")
    
    return open(path).read()
```

---

## 8. Command Injection

### Como Identificar
```python
# VULNERÁVEL
os.system(f"ping {user_input}")
subprocess.call(f"convert {filename}", shell=True)
```

### Como Atacar
```
# Input malicioso
; cat /etc/passwd
| cat /etc/passwd
`cat /etc/passwd`
$(cat /etc/passwd)
```

### Remediação
```python
# Usar lista de argumentos, não shell=True
subprocess.run(["ping", "-c", "4", user_input], shell=False)

# Validar input
import re
if not re.match(r'^[\d.]+$', user_input):
    raise ValueError("Invalid IP")
```

---

## 9. Mass Assignment

### Como Identificar
```python
# VULNERÁVEL - aceita todos os campos
@app.post("/users")
def create_user(data: dict):
    user = User(**data)  # Pode incluir is_admin=True!
    db.add(user)
```

### Como Atacar
```json
{
  "username": "hacker",
  "email": "hacker@evil.com",
  "is_admin": true,
  "role": "superuser"
}
```

### Remediação
```python
# Usar schema específico
class CreateUserRequest(BaseModel):
    username: str
    email: str
    # Não incluir is_admin, role

@app.post("/users")
def create_user(data: CreateUserRequest):
    user = User(
        username=data.username,
        email=data.email,
        is_admin=False  # Sempre default seguro
    )
```

---

## 10. Rate Limiting Bypass

### Técnicas de Bypass
```
# Headers de proxy
X-Forwarded-For: 127.0.0.1
X-Real-IP: different-ip
X-Originating-IP: different-ip

# Case variations
/api/login
/API/LOGIN
/api/Login

# Path manipulation
/api/login/
/api//login
/api/login?x=1
```

### Remediação
```python
# Rate limit por user ID, não só IP
# Ignorar headers de proxy não confiáveis
# Normalizar paths antes de rate limiting
```
