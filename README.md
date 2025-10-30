

# C# Unity Code Style (Naming)

## 1. Переменные

### Приватные поля
- Формат: `_camelCase`
- Примеры:
```csharp
private int _health;
private Rigidbody _rigidbody;
````

### Публичные поля

* Формат: `PascalCase` (желательно через свойства)
* Примеры:

```csharp
public int Health { get; private set; }
public float MoveSpeed = 5f;
```

### Константы

* Формат: `PascalCase`
* Примеры:

```csharp
private const float MaxSpeed = 10f;
```

---

## 2. Свойства

* Формат: `PascalCase`
* Примеры:

```csharp
public int Health { get; private set; }
public Vector3 PlayerPosition { get; set; }
```

---

## 3. Методы

* Формат: `PascalCase`, желательно глагол или глагол + существительное
* Примеры:

```csharp
private void MovePlayer() { ... }
public void TakeDamage(int amount) { ... }
private bool IsGrounded() { ... }
```

---

## 4. События / Делегаты

* Формат: `PascalCase`, без `Event` в конце
* Примеры:

```csharp
public event Action OnPlayerDeath;
public event Action<int> OnScoreChanged;
```
