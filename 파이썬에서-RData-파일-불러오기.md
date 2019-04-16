### pyreadr 패키지를 이용
`#pip install pyreadr`을 이용해 설치 후<p>

```{.python}
import pyreadr
data = pyreadr.read_r("data.RData")["data"]
```
소스코드로 dataframe 형식으로 불러올 수 있음