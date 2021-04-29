# Simple Moving Average

```go
sma := new(ma.Ticker).NewSMA(9)
sma.Update(v.Close, time.Unix(0, v.Time*int64(time.Millisecond)))
value := sma.Sum()
```

# Exponential Moving Average

```go

```

# Weighted Moving Average

# Double Exponential Moving Average

# Triple Exponential Moving Average

# Triangular Moving Average

# Kaufman Adaptive Moving Average

# MESA Adaptive Moving Average

# Triple Exponential Moving Average