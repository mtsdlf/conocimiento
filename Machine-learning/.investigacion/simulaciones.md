# Simulaciones de Machine learning

Código de las cuentas y simulaciones propias que citan las notas, tal como se corrió el 2026-12-26 (Python 3.13; scikit-learn 1.10.0, numpy 2.5.5 y PostgreSQL 18 donde se usan).

## ej.py

```python
import os
os.environ["OMP_NUM_THREADS"]="2"
import numpy as np, math
print("== perdida")
def desc(rho,n=6):
    w=0;h=[]
    for _ in range(n):
        w-=rho*2*(w-3); h.append(round(w,3))
    return h
for r in(.01,.1,1.1):print(r,desc(r))
print(-math.log(.9),-math.log(.6),-math.log(.01))
# logloss misma exactitud
print("== arbol por profundidad, sinus")
from sklearn.tree import DecisionTreeRegressor
rng=np.random.default_rng(0)
f=lambda x:np.sin(x)
x=rng.uniform(0,6,200);y=f(x)+rng.normal(0,.3,200)
xt=rng.uniform(0,6,10000);yt=f(xt)+rng.normal(0,.3,10000)
for d in(1,2,3,4,6,8,None):
    m=DecisionTreeRegressor(max_depth=d,random_state=0).fit(x[:,None],y)
    r=lambda a,b:np.sqrt(np.mean((m.predict(a[:,None])-b)**2))
    print(d,m.get_n_leaves(),round(r(x,y),3),round(r(xt,yt),3))
print("== grupos")
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import KFold,GroupKFold,cross_val_score
res=[]
for s in range(3):
    rng=np.random.default_rng(s)
    G=200;k=5
    g=np.repeat(np.arange(G),k)
    perfil=rng.normal(size=(G,5)); lab=rng.integers(0,2,G)
    X=perfil[g]+rng.normal(0,.2,(G*k,5)); Y=lab[g]
    m=RandomForestClassifier(30,random_state=0,n_jobs=1)
    a=cross_val_score(m,X,Y,cv=KFold(5,shuffle=True,random_state=0)).mean()
    b=cross_val_score(m,X,Y,cv=GroupKFold(5),groups=g).mean()
    res.append((a,b));print(s,round(a,3),round(b,3))
print(np.mean(res,0))
print("== fuga seleccion")
from sklearn.feature_selection import SelectKBest,f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.model_selection import train_test_split
A=[];B=[]
for s in range(8):
    rng=np.random.default_rng(s)
    X=rng.normal(size=(200,10000)); y=rng.integers(0,2,200)
    Xs=SelectKBest(f_classif,k=25).fit_transform(X,y)
    a,b,c,d=train_test_split(Xs,y,random_state=s); A.append(LogisticRegression().fit(a,c).score(b,d))
    a,b,c,d=train_test_split(X,y,random_state=s); B.append(make_pipeline(SelectKBest(f_classif,k=25),LogisticRegression()).fit(a,c).score(b,d))
print(np.mean(A),min(A),max(A),np.mean(B),min(B),max(B))
print("== extrapolar")
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.linear_model import LinearRegression
rng=np.random.default_rng(0)
m2=rng.uniform(30,150,1000); p=2*m2+rng.normal(0,10,1000)
for n,m in(("lineal",LinearRegression()),("boosting",HistGradientBoostingRegressor(random_state=0)),("bosque",__import__('sklearn.ensemble',fromlist=['x']).RandomForestRegressor(50,random_state=0,n_jobs=1))):
    m.fit(m2[:,None],p);print(n,m.predict([[100],[150],[200],[300]]).round(1))
```

## fuga.py

```python
import numpy as np
from sklearn.feature_selection import SelectKBest
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline

mal, bien = [], []
for semilla in range(10):
    azar = np.random.default_rng(semilla)
    X = azar.normal(size=(200, 10_000))   # columnas de ruido
    y = azar.integers(0, 2, 200)          # moneda al aire
    elegidas = SelectKBest(k=25).fit_transform(X, y)      # mira las 200 filas
    mal.append(cross_val_score(LogisticRegression(), elegidas, y).mean())
    cadena = make_pipeline(SelectKBest(k=25), LogisticRegression())
    bien.append(cross_val_score(cadena, X, y).mean())     # elige en cada pliegue
print(np.mean(mal), np.mean(bien))
print(min(mal),max(mal),min(bien),max(bien))
```

## red.py

```python
# red 2-3-1 en Python puro: XOR
import math,random
random.seed(1)
D=[((0,0),0),((0,1),1),((1,0),1),((1,1),0)]
H=4
W=[[random.uniform(-1,1) for _ in range(3)] for _ in range(H)]  # 2 pesos + sesgo
V=[random.uniform(-1,1) for _ in range(H+1)]
def ida(x):
    z=[w[0]*x[0]+w[1]*x[1]+w[2] for w in W]
    h=[max(0,a) for a in z]
    s=sum(v*a for v,a in zip(V,h))+V[H]
    return z,h,1/(1+math.exp(-s))
def perdida(): return sum(-math.log(p if y else 1-p) for x,y in D for p in [ida(x)[2]])/4
def grad():
    gW=[[0]*3 for _ in W]; gV=[0]*(H+1)
    for x,y in D:
        z,h,p=ida(x); d=(p-y)/4
        for j in range(H):
            gV[j]+=d*h[j]
            if z[j]>0:
                for k,e in enumerate((x[0],x[1],1)): gW[j][k]+=d*V[j]*e
        gV[H]+=d
    return gW,gV
# chequeo numerico
gW,gV=grad();e=1e-6
W[0][0]+=e;a=perdida();W[0][0]-=2*e;b=perdida();W[0][0]+=e
print("grad",gW[0][0],(a-b)/(2*e)); V[1]+=e;a=perdida();V[1]-=2*e;b=perdida();V[1]+=e;print(gV[1],(a-b)/(2*e))
for t in range(2001):
    if t in(0,100,500,1000,2000):print(t,round(perdida(),4),[round(ida(x)[2],3) for x,_ in D])
    gW,gV=grad()
    for j in range(H):
        for k in range(3):W[j][k]-=.5*gW[j][k]
    for j in range(H+1):V[j]-=.5*gV[j]
def corr(seed,H_):
    global W,V,H
    random.seed(seed);H=H_
    W=[[random.uniform(-1,1) for _ in range(3)] for _ in range(H)];V=[random.uniform(-1,1) for _ in range(H+1)]
    for t in range(2000):
        gW,gV=grad()
        for j in range(H):
            for k in range(3):W[j][k]-=.5*gW[j][k]
        for j in range(H+1):V[j]-=.5*gV[j]
    return perdida()<.05
for h in(2,4,8):print(h,sum(corr(s,h) for s in range(50)),"de 50")
# numero de un paso a mano: 1 neurona oculta
x,w,v,y=2,0.5,1.0,1
h=max(0,w*x);p=1/(1+math.exp(-v*h));print("paso",h,p,-math.log(p),"dL/dv",(p-y)*h,"dL/dw",(p-y)*v*x)
w2=w-.1*(p-y)*v*x;v2=v-.1*(p-y)*h;p2=1/(1+math.exp(-v2*max(0,w2*x)));print(w2,v2,p2,-math.log(p2))
```

## shap.py

```python
from itertools import permutations
# riesgo en puntos: base 8; atraso +10; antiguedad corta +4; juntos +6 extra; ingreso alto -2
def v(S):
    r=8
    if 'atraso' in S:r+=12
    if 'corta' in S:r+=6
    if 'atraso' in S and 'corta' in S:r+=6
    if 'ingreso' in S:r-=2
    return r
N=['atraso','corta','ingreso']
P=list(permutations(N))
for p in P:
    S=[];o={}
    for a in p:
        b=v(S);S.append(a);o[a]=v(S)-b
    print(p,o)
phi={a:sum(v(p[:p.index(a)+1])-v(p[:p.index(a)]) for p in P)/6 for a in N};print(phi,v([]),v(N))
# correlacion: modelo usa solo A; B=copia de A (ambas binarias 50/50). caso A=B=1. f=20*A
# intervencional: v({B}) promedia A de la poblacion ->10 ; observacional: v({B})=E[f|B=1]=20
for nombre,vb in(("interv",10),("observ",20)):
    V={():10,('A',):20,('B',):vb,('A','B'):20}
    print(nombre,"A",(V[('A',)]-V[()]+V[('A','B')]-V[('B',)])/2,"B",(V[('B',)]-V[()]+V[('A','B')]-V[('A',)])/2)
```

## cuentas.py

```python
from math import sqrt
import random
B=[(.8,100,80),(.3,200,60),(.05,800,40),(.01,1000,10),(10/7900,7900,10)]
N=sum(b[1] for b in B);P=sum(b[2] for b in B);print(N,P)
n=vp=0
ap=0;auc=0
for p,c,f in B:
    r0=vp/P; auc+=(c-f)/(N-P)*(vp+f/2)/P
    n+=c;vp+=f;fp=n-vp;fn=P-vp
    ap+=(vp/P-r0)*vp/n
    print(p,'alertas',n,'VP',vp,'FP',fp,'FN',fn,'prec',vp/n,'rec',vp/P,'fpr',fp/(N-P),'acc',1-(fp+fn)/N,'F1',2*vp/(n+P),'costo',10*fp+500*fn,'NB',vp/N-fp/N*(1/50))
print('auc',auc,'ap',ap)
br=sum(c*p*(1-p) for p,c,f in B)/N;print('brier',br,'const',.02*.98)
print('rebalanceado 1:1');b2=0;ece=0
for p,c,f in B:
    q=49*p/(49*p+1-p); b2+=(f*(1-q)**2+(c-f)*q*q)/N; ece+=c/N*abs(q-p)
    print(p,q,'vuelve',q/(q+49*(1-q)))
print('brier',b2,'ece',ece,'suma esperada',sum(c*49*p/(49*p+1-p) for p,c,f in B))
def se(p,n):return 196*sqrt(p*(1-p)/n)
print('ic',se(.98,1000),se(.8,50),'rec90/200',se(.9,200),'prec',se(180/1100,1100),'A',se(.96,150),'B',se(.72,50))
# precision con prevalencia 50% mismas tasas
t,f=.9,920/9800;print('fpr',f,'prec 50%',t*.5/(t*.5+f*.5),'prec .5%',t*.005/(t*.005+f*.995))
print('chould',[p/(1-p)*4*.9 for p in(.02,.05)])
print('seg',144/1014,36/86,870/8850,50/950, 150/9000)
r=[2,2,3,3,20]
for c in(2,3,6):
    print(c,sum(abs(x-c) for x in r)/5,sqrt(sum((x-c)**2 for x in r)/5),sum(abs(x-c)/x for x in r)/5)
```

## boot.py

```python
import random
random.seed(7)
# 200 fraudes: (lo detecta A, lo detecta B)
casos = [(1, 1)]*172 + [(1, 0)]*8 + [(0, 1)]*14 + [(0, 0)]*6
difs = []
for _ in range(10_000):
    m = random.choices(casos, k=len(casos))
    difs.append(100 * sum(b - a for a, b in m) / len(m))
difs.sort()
print(difs[250], difs[9749])
```

## grupo.py

```python
# 200 fraudes de 40 clientes, 5 cada uno; el modelo acierta o falla casi por cliente
import random
random.seed(7)
clientes=[[1]*5]*34+[[0]*5]*2+[[1,1,1,0,0]]*2+[[1,1,0,0,0]]*2
filas=[x for c in clientes for x in c];print(len(filas),sum(filas)/len(filas))
def ic(f):
    v=sorted(f() for _ in range(10000));return v[250],v[9749]
print(ic(lambda:sum(random.choices(filas,k=200))/2))
def g():
    return sum(sum(c) for c in random.choices(clientes,k=40))/2
print(ic(g))
```

## categorias.py

```python
# 1000 comercios con 2 filas cada uno, etiqueta al azar: no hay nada que aprender
import random
r=random.Random(7)
def auc(s,y):
    o=sorted(zip(s,y)); n1=sum(y); n0=len(y)-n1; i=0; R=0
    while i<len(o):
        j=i
        while j<len(o) and o[j][0]==o[i][0]: j+=1
        R+=sum(t for _,t in o[i:j])*(i+1+j)/2; i=j
    return (R-n1*(n1+1)/2)/(n1*n0)
def prom(filas,m,g):
    d={}
    for c,y in filas: a=d.setdefault(c,[0,0]); a[0]+=y; a[1]+=1
    return lambda c: (d.get(c,[0,0])[0]+m*g)/(d.get(c,[0,0])[1]+m)
tr=[(c,r.randint(0,1)) for c in range(1000) for _ in range(2)]
te=[(c,r.randint(0,1)) for c in range(1000) for _ in range(2)]
g=sum(y for _,y in tr)/len(tr)
f=prom(tr,10,g)
print("ingenua, entrenamiento",round(auc([f(c) for c,_ in tr],[y for _,y in tr]),2))
print("ingenua, casos nuevos ",round(auc([f(c) for c,_ in te],[y for _,y in te]),2))
idx=list(range(len(tr))); r.shuffle(idx); s=[0]*len(tr)
for k in range(5):
    fuera=set(idx[k::5]); resto=[tr[i] for i in idx if i not in fuera]
    gk=sum(y for _,y in resto)/len(resto); h=prom(resto,10,gk)
    for i in fuera: s[i]=h(tr[i][0])
print("cruzada, entrenamiento",round(auc(s,[y for _,y in tr]),2))
l=3/13; print("rubro",l,l*2/3+(1-l)*.1)
```

## instante.py

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
create table pred (cliente, t_pred);
create table atraso (cliente, t_hecho, t_disponible, cuotas);
insert into pred values
 ('ana','2026-03-10'), ('ana','2026-03-25'), ('beto','2026-03-10');
insert into atraso values
 ('ana','2026-02-28','2026-03-01',0),
 ('ana','2026-03-09','2026-03-12',2),
 ('ana','2026-03-09','2026-03-28',1),   -- corrección del mismo hecho
 ('ana','2026-03-20','2026-03-27',3),
 ('beto','2025-10-01','2025-10-02',4);
""")
consulta = """
select p.cliente, p.t_pred,
  (select a.cuotas from atraso a
    where a.cliente = p.cliente {filtro}
    order by a.t_hecho desc, a.t_disponible desc limit 1)
from pred p order by p.cliente, p.t_pred"""
casos = {
 "último valor":  "",
 "por hecho":     "and a.t_hecho <= p.t_pred",
 "por instante":  "and a.t_hecho <= p.t_pred and a.t_disponible <= p.t_pred",
 "con plazo":     """and a.t_hecho <= p.t_pred and a.t_disponible <= p.t_pred
                     and a.t_hecho >= date(p.t_pred, '-90 days')""",
}
for nombre, filtro in casos.items():
    print(nombre, [f[2] for f in db.execute(consulta.format(filtro=filtro))])
```

## particion.py

```python
import random, hashlib
def sorteo(ids):
    ids=sorted(ids); random.Random(7).shuffle(ids); return set(ids[:len(ids)//5])
def hash_(ids):
    return {i for i in ids if int(hashlib.sha256(f"abandono-1:{i}".encode()).hexdigest(),16)%100<20}
a=list(range(1000)); b=a+[1000]
for f in (sorteo,hash_):
    x,y=f(a),f(b); print(f.__name__,len(x),len(y),"cambian de lado:",len((x^y)&set(a)))
print((0.1+0.2)+0.3,0.1+(0.2+0.3))
```

## deriva.py

```python
import random, math
r=random.Random(7); N=20000
sig=lambda z:1/(1+math.exp(-z))
def datos(mu,b0): 
    X=[r.gauss(mu,1) for _ in range(N)]; return X,[int(r.random()<sig(b0+x)) for x in X]
def psi(a,b,k=10):
    s=sorted(a); c=[s[len(s)*i//k] for i in range(1,k)]
    def p(v):
        n=[0]*k
        for x in v: n[sum(x>=t for t in c)]+=1
        return [max(q/len(v),1e-6) for q in n]
    return sum((q-w)*math.log(q/w) for w,q in zip(p(a),p(b)))
ref=datos(0,-1)
for n,(mu,b0) in {"referencia":(0,-1),"cambian los clientes":(0.7,-1),"cambia la relación":(0,0)}.items():
    X,Y=datos(mu,b0); P=[sig(-1+x) for x in X]
    print(n,"PSI",round(psi(ref[0],X),3),"predicho",round(sum(P)/N,3),"observado",round(sum(Y)/N,3))
print(1-.95**100)
```

## edad.py

```python
# Relación que se mueve de a poco; etiqueta que madura con un mes de demora.
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
rng=np.random.default_rng(7); N=20000
def mes(t):
    a=np.radians(8*t)            # la relación gira 8 grados por mes
    X=rng.normal(size=(N,2)); z=-1.5+1.5*(np.cos(a)*X[:,0]+np.sin(a)*X[:,1])
    return X,(rng.random(N)<1/(1+np.exp(-z))).astype(int)
M={t:mes(t) for t in range(0,14)}
fit=lambda t:LogisticRegression().fit(*M[t])
auc=lambda m,t:roc_auc_score(M[t][1],m.predict_proba(M[t][0])[:,1])
for e in range(1,8):
    v=[auc(fit(t),t+e) for t in range(0,14-e)]
    v=v[:7]; print("edad",e,"n",len(v),"AUC",round(np.mean(v),3), round(min(v),3),round(max(v),3))
```

## pruebas_fuga.py

Tarda un minuto y medio. Las columnas de salida son: partición por fila, partición por cliente, etiquetas mezcladas por fila y etiquetas mezcladas por cliente entero.

```python
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.feature_selection import SelectKBest
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import GroupKFold, KFold, cross_val_score

def acierto(X, y, cv, grupos=None):
    return cross_val_score(RandomForestClassifier(30, random_state=0), X, y, cv=cv, groups=grupos).mean()

def casos(azar, senal, filas=5, clientes=200):
    cliente = np.repeat(np.arange(clientes), filas)
    perfil = azar.normal(size=(clientes, 5))
    etiqueta = (senal * perfil[:, 0] + azar.normal(size=clientes) > 0).astype(int)
    X = perfil[cliente] + azar.normal(0, .2, (clientes * filas, 5))
    return X, etiqueta, cliente

al_azar, por_cliente = KFold(5, shuffle=True, random_state=0), GroupKFold(5)
for nombre, senal, filas, clientes in (("sin señal, 5 filas por cliente", 0, 5, 200),
                             ("con señal, 5 filas por cliente", 1, 5, 200),
                             ("con señal, 1 fila por cliente", 1, 1, 1000)):
    r = []
    for semilla in range(10):
        azar = np.random.default_rng(semilla)
        X, etiqueta, cliente = casos(azar, senal, filas, clientes)
        y = etiqueta[cliente]
        r.append([acierto(X, y, al_azar), acierto(X, y, por_cliente, cliente),
                  acierto(X, azar.permutation(y), al_azar),
                  acierto(X, azar.permutation(etiqueta)[cliente], al_azar)])
    r = np.array(r)
    print(nombre, "| por fila, por cliente, mezcla por fila, mezcla por cliente:", r.mean(0).round(2), "min", r.min(0).round(2), "max", r.max(0).round(2))

# La mezcla sí ve la selección hecha con todas las filas
v = []
for semilla in range(10):
    azar = np.random.default_rng(semilla)
    X, y = azar.normal(size=(200, 10_000)), azar.integers(0, 2, 200)
    y = azar.permutation(y)
    v.append(cross_val_score(LogisticRegression(), SelectKBest(k=25).fit_transform(X, y), y).mean())
print("selección antes de partir, etiquetas mezcladas:", round(np.mean(v), 2))

# Duplicados exactos que ya venían en los datos: 500 filas, cada una dos veces
v = []
for semilla in range(10):
    azar = np.random.default_rng(semilla)
    i = np.repeat(np.arange(500), 2); X = azar.normal(size=(500, 5))[i]; y = azar.integers(0, 2, 500)[i]
    v.append([acierto(X, y, al_azar), acierto(X, azar.permutation(y), al_azar), acierto(X, y, por_cliente, i)])
print("duplicados: por fila, mezcla por fila, copias juntas:", np.mean(v, 0).round(2))
```

```text
sin señal, 5 filas por cliente   0,82  0,47  0,51  0,82
con señal, 5 filas por cliente   0,85  0,69  0,50  0,82
con señal, 1 fila por cliente    0,73  0,73  0,51  0,50
selección antes de partir, etiquetas mezcladas: 0,84
duplicados (por fila, mezcla por fila, copias juntas): 0,90  0,50  0,51
```
