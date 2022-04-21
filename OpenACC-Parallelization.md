# mod_moloch

## 21/04/2022

```
pfesat:
    116, include 'pfesat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfesat_water:
    116, include 'pfesat.inc'
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    126, Generating enter data create(p2d(:,:))
    130, Generating enter data create(s(:,:,:))
    132, Generating enter data create(wx(:,:,:))
    138, Generating enter data create(wz(:,:,:))
    140, Generating enter data create(wfw(:,:))
    142, Generating enter data create(p0(:,:,:))
    144, Generating enter data create(zpby(:,:))
    146, Generating enter data create(zpbw(:,:))
    148, Generating enter data create(mx2(:,:))
    150, Generating enter data create(rmu(:,:))
    152, Generating enter data create(rmv(:,:))
    158, Generating enter data create(tkex(:,:,:))
init_moloch:
    200, Generating enter data create(mu(:,:))
    203, Generating enter data create(mx(:,:))
    212, Generating enter data create(ps(:,:))
    214, Generating enter data create(fmz(:,:,:))
    216, Generating enter data create(fmzf(:,:,:))
    218, Generating enter data create(pai(:,:,:))
    220, Generating enter data create(tetav(:,:,:))
    222, Generating enter data create(u(:,:,:))
    224, Generating enter data create(ux(:,:,:))
    226, Generating enter data create(v(:,:,:))
    228, Generating enter data create(vx(:,:,:))
    230, Generating enter data create(w(:,:,:))
    232, Generating enter data create(tvirt(:,:,:))
    234, Generating enter data create(zeta(:,:,:))
    236, Generating enter data create(p(:,:,:))
    238, Generating enter data create(t(:,:,:))
    240, Generating enter data create(rho(:,:,:))
    242, Generating enter data create(qx(:,:,:,:))
    244, Generating enter data create(qsat(:,:,:))
    246, Generating enter data create(qv(:,:,:))
    249, Generating enter data create(qc(:,:,:))
    254, Generating enter data create(qr(:,:,:),qi(:,:,:),qs(:,:,:))
    269, Generating enter data create(trac(:,:,:,:))
    293, Generating update device(zeta(:,:,:))
moloch:
    320, Generating update device(pai(:,:,:),t(:,:,:))
    321, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        323, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        324,   ! blockidx%x threadidx%x collapsed
        325,   ! blockidx%x threadidx%x collapsed
    332, Generating update self(qsat(:,:,:),p(:,:,:))
    335, Generating update device(qr(:,:,:),qi(:,:,:),qc(:,:,:),qs(:,:,:),qv(:,:,:))
    336, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        338, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        339,   ! blockidx%x threadidx%x collapsed
        340,   ! blockidx%x threadidx%x collapsed
    348, Generating update self(tvirt(:,:,:))
    364, Generating update device(qv(:,:,:),qc(:,:,:))
    365, Generating present(t(:,:,:),tvirt(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        367, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        368,   ! blockidx%x threadidx%x collapsed
        369,   ! blockidx%x threadidx%x collapsed
    377, Generating update device(qv(:,:,:))
    378, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        380, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        381,   ! blockidx%x threadidx%x collapsed
        382,   ! blockidx%x threadidx%x collapsed
    388, Generating update self(tvirt(:,:,:))
    397, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        399, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        400,   ! blockidx%x threadidx%x collapsed
        401,   ! blockidx%x threadidx%x collapsed
    407, Generating update self(tetav(:,:,:))
    424, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    425, Loop is parallelizable
         Generating NVIDIA GPU code
        425,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    444, Generating update device(tetav(:,:,:),pai(:,:,:))
    447, Generating present(pai(:,:,:),pf(:,:,:))
         Generating implicit create(pai$f(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    448, Loop is parallelizable
         Generating NVIDIA GPU code
        448,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    451, Generating present(pai(:,:,:),pf(:,:,:))
         Generating implicit create(pai$f445(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    452, Loop is parallelizable
         Generating NVIDIA GPU code
        452,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    454, Generating update self(pai(:,:,:))
    469, Generating present(tvirt(:,:,:),tetav(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        471, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        472,   ! blockidx%x threadidx%x collapsed
        473,   ! blockidx%x threadidx%x collapsed
    479, Generating update self(tvirt(:,:,:))
    483, Generating update device(qr(:,:,:),qi(:,:,:),qc(:,:,:),qv(:,:,:),qs(:,:,:))
    484, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        486, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        487,   ! blockidx%x threadidx%x collapsed
        488,   ! blockidx%x threadidx%x collapsed
    496, Generating update device(qv(:,:,:),qc(:,:,:))
    497, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        499, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        500,   ! blockidx%x threadidx%x collapsed
        501,   ! blockidx%x threadidx%x collapsed
    509, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:))
         Generating NVIDIA GPU code
        511, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        512,   ! blockidx%x threadidx%x collapsed
        513,   ! blockidx%x threadidx%x collapsed
    520, Generating update self(t(:,:,:))
    523, Generating update self(qv(:,:,:))
    533, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),rho(:,:,:))
         Generating NVIDIA GPU code
        535, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        536,   ! blockidx%x threadidx%x collapsed
        537,   ! blockidx%x threadidx%x collapsed
    544, Generating update self(rho(:,:,:),p(:,:,:))
    547, Generating present(zeta(:,:,:),tvirt(:,:,:),ps(:,:),p(:,:,:))
         Generating NVIDIA GPU code
        549, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        550,   ! blockidx%x threadidx%x collapsed
    560, Generating update self(ps(:,:))
    564, Generating present(p(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        566, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        567,   ! blockidx%x threadidx%x collapsed
        568,   ! blockidx%x threadidx%x collapsed
    574, Generating update self(qsat(:,:,:))
filtpai:
    764, Generating update self(pai(:,:,:))
    766, Generating update device(pai(:,:,:))
    768, Generating present(p2d(:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        770, !$acc loop seq
        772, !$acc loop vector(128) collapse(2) ! threadidx%x
        773,   ! threadidx%x collapsed
        780, !$acc loop vector(128) collapse(2) ! threadidx%x
        781,   ! threadidx%x collapsed
    770, Complex loop carried dependence of pai,p2d prevents parallelization
         Loop carried dependence of pai prevents parallelization
         Loop carried backward dependence of pai prevents vectorization
    772, Loop is parallelizable
    773, Loop is parallelizable
    780, Loop is parallelizable
    781, Loop is parallelizable
filttheta:
    793, Generating update self(tetav(:,:,:))
    795, Generating update device(tetav(:,:,:))
    797, Generating present(p2d(:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        799, !$acc loop seq
        801, !$acc loop vector(128) collapse(2) ! threadidx%x
        802,   ! threadidx%x collapsed
        809, !$acc loop vector(128) collapse(2) ! threadidx%x
        810,   ! threadidx%x collapsed
    799, Complex loop carried dependence of tetav,p2d prevents parallelization
         Loop carried dependence of tetav prevents parallelization
         Loop carried backward dependence of tetav prevents vectorization
    801, Loop is parallelizable
    802, Loop is parallelizable
    809, Loop is parallelizable
    810, Loop is parallelizable
rdeno:
   1238, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1268, Generating present(wfw(:,:))
         Generating NVIDIA GPU code
       1269, !$acc loop vector(128) ! threadidx%x
   1269, Loop is parallelizable
   1275, Generating present(s(:,:,:),fmzf(:,:,:),pp(:,:,:),fmz(:,:,:),wfw(:,:),wz(:,:,:))
         Generating NVIDIA GPU code
       1277, !$acc loop gang ! blockidx%x
       1279, !$acc loop seq
       1281, !$acc loop vector(128) ! threadidx%x
       1304, !$acc loop vector(128) ! threadidx%x
       1305, !$acc loop seq
   1279, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1281, Loop is parallelizable
   1304, Loop is parallelizable
   1305, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1322, Generating present(fmz(:,:,:),wfw(:,:),wz(:,:,:),s(:,:,:),fmzf(:,:,:))
         Generating NVIDIA GPU code
       1324, !$acc loop gang ! blockidx%x
       1326, !$acc loop seq
       1328, !$acc loop vector(128) ! threadidx%x
       1351, !$acc loop vector(128) ! threadidx%x
       1357, !$acc loop seq
       1359, !$acc loop vector(128) ! threadidx%x
   1326, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1328, Loop is parallelizable
   1351, Loop is parallelizable
   1357, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1359, Loop is parallelizable
   1377, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1378, !$acc loop seq
       1379, !$acc loop vector(128) ! threadidx%x
   1378, Loop is parallelizable
   1379, Loop is parallelizable
   1386, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1387, !$acc loop seq
       1388, !$acc loop vector(128) ! threadidx%x
   1387, Loop is parallelizable
   1388, Loop is parallelizable
   1395, Generating update self(wz(:,:,:))
   1397, Generating update device(wz(:,:,:))
   1403, Generating present(pp(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx(:,:),p0(:,:,:))
         Generating NVIDIA GPU code
       1405, !$acc loop gang ! blockidx%x
       1407, !$acc loop seq
       1409, !$acc loop vector(128) ! threadidx%x
       1430, !$acc loop seq
       1432, !$acc loop vector(128) ! threadidx%x
   1407, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1409, Loop is parallelizable
   1430, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1432, Loop is parallelizable
   1454, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1455, !$acc loop seq
       1456, !$acc loop vector(128) ! threadidx%x
   1455, Loop is parallelizable
   1456, Loop is parallelizable
   1464, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1465, !$acc loop seq
       1466, !$acc loop vector(128) ! threadidx%x
   1465, Loop is parallelizable
   1466, Loop is parallelizable
   1473, Generating update self(p0(:,:,:))
   1475, Generating update device(p0(:,:,:))
   1479, Generating present(p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),pp(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1481, !$acc loop gang ! blockidx%x
       1483, !$acc loop vector(128) ! threadidx%x
       1485, !$acc loop seq
       1506, !$acc loop vector(128) ! threadidx%x
       1508, !$acc loop seq
   1483, Loop is parallelizable
   1506, Loop is parallelizable
   1532, Generating present(pp(:,:,:),p0(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1534, !$acc loop gang ! blockidx%x
       1536, !$acc loop seq
       1538, !$acc loop vector(128) ! threadidx%x
       1558, !$acc loop seq
       1560, !$acc loop vector(128) ! threadidx%x
   1536, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1538, Loop is parallelizable
   1558, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1560, Loop is parallelizable
   1581, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1583, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1584,   ! blockidx%x threadidx%x collapsed
   1592, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1594, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1595,   ! blockidx%x threadidx%x collapsed
   1602, Generating update self(p0(:,:,:))
   1604, Generating update device(p0(:,:,:))
   1608, Generating present(pp(:,:,:),p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),rmu(:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1610, !$acc loop gang ! blockidx%x
       1612, !$acc loop vector(128) ! threadidx%x
       1614, !$acc loop seq
       1635, !$acc loop vector(128) ! threadidx%x
       1637, !$acc loop seq
   1612, Loop is parallelizable
   1635, Loop is parallelizable
```

## 05/04/2022

```
pfesat:
    116, include 'pfwsat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    121, Generating enter data create(gzitak(:))
    123, Generating enter data create(gzitakh(:))
    125, Generating enter data create(p2d(:,:))
    127, Generating enter data create(deltaw(:,:,:))
    129, Generating enter data create(s(:,:,:))
    131, Generating enter data create(wx(:,:,:))
    133, Generating enter data create(zdiv2(:,:,:))
    135, Generating enter data create(wwkw(:,:,:))
    137, Generating enter data create(wz(:,:,:))
    139, Generating enter data create(wfw(:,:))
    141, Generating enter data create(p0(:,:,:))
    143, Generating enter data create(zpby(:,:))
    145, Generating enter data create(zpbw(:,:))
    147, Generating enter data create(mx2(:,:))
    149, Generating enter data create(rmu(:,:))
    151, Generating enter data create(rmv(:,:))
    153, Generating enter data create(coru(:,:))
    157, Generating enter data create(tkex(:,:,:))
    162, Generating enter data create(qen0(:,:,:),ten0(:,:,:))
    167, Generating enter data create(chiten0(:,:,:,:))
    172, Generating enter data create(vd(:,:,:))
    176, Generating enter data create(zetau(:,:,:),zetav(:,:,:))
    188, Generating enter data create(pf(:,:,:))
init_moloch:
    199, Generating enter data create(mu(:,:))
    202, Generating enter data create(mx(:,:))
    204, Generating enter data create(hx(:,:))
    206, Generating enter data create(hy(:,:))
    211, Generating enter data create(ps(:,:))
    213, Generating enter data create(fmz(:,:,:))
    215, Generating enter data create(fmzf(:,:,:))
    217, Generating enter data create(pai(:,:,:))
    219, Generating enter data create(tetav(:,:,:))
    221, Generating enter data create(u(:,:,:))
    223, Generating enter data create(ux(:,:,:))
    225, Generating enter data create(v(:,:,:))
    227, Generating enter data create(vx(:,:,:))
    229, Generating enter data create(w(:,:,:))
    231, Generating enter data create(tvirt(:,:,:))
    233, Generating enter data create(zeta(:,:,:))
    235, Generating enter data create(p(:,:,:))
    237, Generating enter data create(t(:,:,:))
    239, Generating enter data create(rho(:,:,:))
    241, Generating enter data create(qx(:,:,:,:))
    243, Generating enter data create(qsat(:,:,:))
    245, Generating enter data create(qv(:,:,:))
    248, Generating enter data create(qc(:,:,:))
    253, Generating enter data create(qr(:,:,:),qi(:,:,:),qs(:,:,:))
    264, Generating enter data create(tke(:,:,:))
    268, Generating enter data create(trac(:,:,:,:))
    271, Generating update device(zeta(:,:,:),zetau(:,:,:))
    273, Generating update device(zeta(:,:,:),zetav(:,:,:))
moloch:
    317, Generating update device(pai(:,:,:),t(:,:,:))
    318, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        320, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        321,   ! blockidx%x threadidx%x collapsed
        322,   ! blockidx%x threadidx%x collapsed
    332, Generating update device(qr(:,:,:),qi(:,:,:),qc(:,:,:),qs(:,:,:),qv(:,:,:))
    333, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        335, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        336,   ! blockidx%x threadidx%x collapsed
        337,   ! blockidx%x threadidx%x collapsed
    359, Generating update device(qc(:,:,:),qv(:,:,:))
    360, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        362, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        363,   ! blockidx%x threadidx%x collapsed
        364,   ! blockidx%x threadidx%x collapsed
    372, Generating update device(qv(:,:,:))
    373, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        375, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        376,   ! blockidx%x threadidx%x collapsed
        377,   ! blockidx%x threadidx%x collapsed
    390, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        392, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        393,   ! blockidx%x threadidx%x collapsed
        394,   ! blockidx%x threadidx%x collapsed
    407, Generating present(ten0(:,:,:),qen0(:,:,:),t(:,:,:),qv(:,:,:))
         Generating implicit create(ten0$f(1:ten0$sd,1:ten0$sd,1:ten0$sd)) [if not already present]
    408, Loop is parallelizable
         Generating NVIDIA GPU code
        408,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    408, Generating present(ten0(:,:,:),t(:,:,:),qv(:,:,:),qen0(:,:,:))
         Generating implicit create(qen0$f(1:qen0$sd,1:qen0$sd,1:qen0$sd)) [if not already present]
    409, Loop is parallelizable
         Generating NVIDIA GPU code
        409,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    414, Generating update device(trac(:,:,:,:))
    415, Generating present(chiten0(:,:,:,:),trac(:,:,:,:))
         Generating implicit create(chiten0$f(1:chiten0$sd9,1:chiten0$sd9,1:chiten0$sd9,1:chiten0$sd9)) [if not already present]
    416, Loop is parallelizable
         Generating NVIDIA GPU code
        416,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(4) ! blockidx%x threadidx%x
    422, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    423, Loop is parallelizable
         Generating NVIDIA GPU code
        423,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    449, Generating present(pai(:,:,:),pf(:,:,:))
         Generating implicit create(pai$f(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    450, Loop is parallelizable
         Generating NVIDIA GPU code
        450,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    453, Generating present(pai(:,:,:),pf(:,:,:))
         Generating implicit create(pai$f733(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    454, Loop is parallelizable
         Generating NVIDIA GPU code
        454,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    469, Generating present(tvirt(:,:,:),tetav(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        471, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        472,   ! blockidx%x threadidx%x collapsed
        473,   ! blockidx%x threadidx%x collapsed
    482, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        484, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        485,   ! blockidx%x threadidx%x collapsed
        486,   ! blockidx%x threadidx%x collapsed
    494, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        496, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        497,   ! blockidx%x threadidx%x collapsed
        498,   ! blockidx%x threadidx%x collapsed
    506, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:))
         Generating NVIDIA GPU code
        508, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        509,   ! blockidx%x threadidx%x collapsed
        510,   ! blockidx%x threadidx%x collapsed
    520, Generating update self(ten0(:,:,:),t(:,:,:))
    528, Generating update self(trac(:,:,:,:),chiten0(:,:,:,:))
    532, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),rho(:,:,:))
         Generating NVIDIA GPU code
        534, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        535,   ! blockidx%x threadidx%x collapsed
        536,   ! blockidx%x threadidx%x collapsed
    545, Generating update device(zeta(:,:,:))
    546, Generating present(zeta(:,:,:),tvirt(:,:,:),ps(:,:),p(:,:,:))
         Generating NVIDIA GPU code
        548, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        549,   ! blockidx%x threadidx%x collapsed
    562, Generating present(p(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        564, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        565,   ! blockidx%x threadidx%x collapsed
        566,   ! blockidx%x threadidx%x collapsed
boundary:
    660, Generating update self(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    667, Generating update device(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    669, Generating update self(trac(:,:,:,:))
    671, Generating update device(trac(:,:,:,:))
    728, Generating update device(vx(:,:,:),ux(:,:,:))
filt3d:
    736, Generating present(p2d(:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
        738, !$acc loop gang ! blockidx%x
        740, !$acc loop vector(128) collapse(2) ! threadidx%x
        741,   ! threadidx%x collapsed
        748, !$acc loop vector(128) collapse(2) ! threadidx%x
        749,   ! threadidx%x collapsed
    740, Loop is parallelizable
    741, Loop is parallelizable
    748, Loop is parallelizable
    749, Loop is parallelizable
filtpai:
    761, Generating update self(pai(:,:,:))
    763, Generating update device(pai(:,:,:))
    765, Generating present(p2d(:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        767, !$acc loop gang ! blockidx%x
        769, !$acc loop vector(128) collapse(2) ! threadidx%x
        770,   ! threadidx%x collapsed
        777, !$acc loop vector(128) collapse(2) ! threadidx%x
        778,   ! threadidx%x collapsed
    769, Loop is parallelizable
    770, Loop is parallelizable
    777, Loop is parallelizable
    778, Loop is parallelizable
filttheta:
    790, Generating update self(tetav(:,:,:))
    792, Generating update device(tetav(:,:,:))
    794, Generating present(p2d(:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        796, !$acc loop gang ! blockidx%x
        798, !$acc loop vector(128) collapse(2) ! threadidx%x
        799,   ! threadidx%x collapsed
        806, !$acc loop vector(128) collapse(2) ! threadidx%x
        807,   ! threadidx%x collapsed
    798, Loop is parallelizable
    799, Loop is parallelizable
    806, Loop is parallelizable
    807, Loop is parallelizable
sound:
    839, Generating update self(tetav(:,:,:))
    841, Generating update device(tetav(:,:,:))
    848, Generating update self(v(:,:,:),u(:,:,:))
    854, Generating update device(u(:,:,:),v(:,:,:))
    856, Generating present(hy(:,:),u(:,:,:),hx(:,:),w(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
        858, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        859,   ! blockidx%x threadidx%x collapsed
    866, Generating present(w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
        868, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        869,   ! blockidx%x threadidx%x collapsed
    877, Generating present(s(:,:,:),gzitak(:),u(:,:,:),v(:,:,:),hx(:,:),hy(:,:))
         Generating NVIDIA GPU code
        879, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        880,   ! blockidx%x threadidx%x collapsed
        881,   ! blockidx%x threadidx%x collapsed
    896, Generating present(rmv(:,:),u(:,:,:),mx(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        898, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        899,   ! blockidx%x threadidx%x collapsed
        900,   ! blockidx%x threadidx%x collapsed
    915, Generating present(rmv(:,:),mx2(:,:),u(:,:,:),rmu(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        917, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        918,   ! blockidx%x threadidx%x collapsed
        919,   ! blockidx%x threadidx%x collapsed
    934, Generating update self(zdiv2(:,:,:))
    936, Generating update device(zdiv2(:,:,:))
    941, Generating present(zdiv2(:,:,:),s(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        943, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        944,   ! blockidx%x threadidx%x collapsed
        945,   ! blockidx%x threadidx%x collapsed
    957, Generating present(tetav(:,:,:),fmz(:,:,:),t(:,:,:),qsat(:,:,:),pai(:,:,:),qv(:,:,:),fmzf(:,:,:),zdiv2(:,:,:),wwkw(:,:,:),ffilt(:),deltaw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
        959, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        960,   ! blockidx%x threadidx%x collapsed
    999, Generating present(deltaw(:,:,:),wwkw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1001, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1002,   ! blockidx%x threadidx%x collapsed
   1011, Generating present(zdiv2(:,:,:),w(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
       1013, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1014,   ! blockidx%x threadidx%x collapsed
       1015,   ! blockidx%x threadidx%x collapsed
   1052, Generating present(zdiv2(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
       1054, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1055,   ! blockidx%x threadidx%x collapsed
       1056,   ! blockidx%x threadidx%x collapsed
   1063, Generating update self(pai(:,:,:),deltaw(:,:,:))
   1066, Generating update device(pai(:,:,:),deltaw(:,:,:))
   1070, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1072, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1073,   ! blockidx%x threadidx%x collapsed
       1074,   ! blockidx%x threadidx%x collapsed
   1091, Generating present(corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),hy(:,:))
         Generating NVIDIA GPU code
       1093, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1094,   ! blockidx%x threadidx%x collapsed
       1095,   ! blockidx%x threadidx%x collapsed
   1113, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1115, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1116,   ! blockidx%x threadidx%x collapsed
       1117,   ! blockidx%x threadidx%x collapsed
   1133, Generating present(hy(:,:),corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),mv(:,:))
         Generating NVIDIA GPU code
       1135, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1136,   ! blockidx%x threadidx%x collapsed
       1137,   ! blockidx%x threadidx%x collapsed
   1160, Generating present(fmzf(:,:,:),w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
       1162, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1163,   ! blockidx%x threadidx%x collapsed
       1164,   ! blockidx%x threadidx%x collapsed
   1170, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1172, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1173,   ! blockidx%x threadidx%x collapsed
   1178, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1180, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1181,   ! blockidx%x threadidx%x collapsed
advection:
   1195, Generating update device(ux(:,:,:),vx(:,:,:))
rdeno:
   1238, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1268, Generating present(wfw(:,:))
         Generating NVIDIA GPU code
       1269, !$acc loop vector(128) ! threadidx%x
   1269, Loop is parallelizable
   1275, Generating present(s(:,:,:),fmzf(:,:,:),pp(:,:,:),fmz(:,:,:),wfw(:,:),wz(:,:,:))
         Generating NVIDIA GPU code
       1277, !$acc loop gang ! blockidx%x
       1279, !$acc loop seq
       1281, !$acc loop vector(128) ! threadidx%x
       1304, !$acc loop vector(128) ! threadidx%x
       1310, !$acc loop seq
       1312, !$acc loop vector(128) ! threadidx%x
   1279, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1281, Loop is parallelizable
   1304, Loop is parallelizable
   1310, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1312, Loop is parallelizable
   1329, Generating present(fmz(:,:,:),wfw(:,:),wz(:,:,:),s(:,:,:),fmzf(:,:,:))
         Generating NVIDIA GPU code
       1331, !$acc loop gang ! blockidx%x
       1333, !$acc loop seq
       1335, !$acc loop vector(128) ! threadidx%x
       1358, !$acc loop vector(128) ! threadidx%x
       1364, !$acc loop seq
       1366, !$acc loop vector(128) ! threadidx%x
   1333, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1335, Loop is parallelizable
   1358, Loop is parallelizable
   1364, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1366, Loop is parallelizable
   1384, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1385, !$acc loop seq
       1386, !$acc loop vector(128) ! threadidx%x
   1385, Loop is parallelizable
   1386, Loop is parallelizable
   1393, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1394, !$acc loop seq
       1395, !$acc loop vector(128) ! threadidx%x
   1394, Loop is parallelizable
   1395, Loop is parallelizable
   1402, Generating update self(wz(:,:,:))
   1404, Generating update device(wz(:,:,:))
   1410, Generating present(pp(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx(:,:),p0(:,:,:))
         Generating NVIDIA GPU code
       1412, !$acc loop gang ! blockidx%x
       1414, !$acc loop seq
       1416, !$acc loop vector(128) ! threadidx%x
       1437, !$acc loop seq
       1439, !$acc loop vector(128) ! threadidx%x
   1414, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1416, Loop is parallelizable
   1437, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1439, Loop is parallelizable
   1461, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1462, !$acc loop seq
       1463, !$acc loop vector(128) ! threadidx%x
   1462, Loop is parallelizable
   1463, Loop is parallelizable
   1471, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1472, !$acc loop seq
       1473, !$acc loop vector(128) ! threadidx%x
   1472, Loop is parallelizable
   1473, Loop is parallelizable
   1480, Generating update self(p0(:,:,:))
   1482, Generating update device(p0(:,:,:))
   1486, Generating present(p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),pp(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1488, !$acc loop gang ! blockidx%x
       1490, !$acc loop vector(128) ! threadidx%x
       1492, !$acc loop seq
       1513, !$acc loop vector(128) ! threadidx%x
       1515, !$acc loop seq
   1490, Loop is parallelizable
   1513, Loop is parallelizable
   1539, Generating present(pp(:,:,:),p0(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1541, !$acc loop gang ! blockidx%x
       1543, !$acc loop seq
       1545, !$acc loop vector(128) ! threadidx%x
       1565, !$acc loop seq
       1567, !$acc loop vector(128) ! threadidx%x
   1543, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1545, Loop is parallelizable
   1565, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1567, Loop is parallelizable
   1588, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1590, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1591,   ! blockidx%x threadidx%x collapsed
   1599, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1601, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1602,   ! blockidx%x threadidx%x collapsed
   1609, Generating update self(p0(:,:,:))
   1611, Generating update device(p0(:,:,:))
   1615, Generating present(pp(:,:,:),p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),rmu(:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1617, !$acc loop gang ! blockidx%x
       1619, !$acc loop vector(128) ! threadidx%x
       1621, !$acc loop seq
       1642, !$acc loop vector(128) ! threadidx%x
       1644, !$acc loop seq
   1619, Loop is parallelizable
   1642, Loop is parallelizable
wstagtox:
   1946, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1948, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1949,   ! blockidx%x threadidx%x collapsed
       1950,   ! blockidx%x threadidx%x collapsed
   1957, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1959, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1960,   ! blockidx%x threadidx%x collapsed
xtowstag:
   1974, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1976, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1977,   ! blockidx%x threadidx%x collapsed
       1978,   ! blockidx%x threadidx%x collapsed
   1985, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1987, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1988,   ! blockidx%x threadidx%x collapsed
xtoustag:
   2002, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2004, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2005,   ! blockidx%x threadidx%x collapsed
       2006,   ! blockidx%x threadidx%x collapsed
   2014, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2016, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2017,   ! blockidx%x threadidx%x collapsed
   2024, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2026, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2027,   ! blockidx%x threadidx%x collapsed
xtovstag:
   2041, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2043, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2044,   ! blockidx%x threadidx%x collapsed
       2045,   ! blockidx%x threadidx%x collapsed
   2053, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2055, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2056,   ! blockidx%x threadidx%x collapsed
   2063, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2065, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2066,   ! blockidx%x threadidx%x collapsed
xtouvstag:
   2080, Generating update self(vx(:,:,:),ux(:,:,:))
   2083, Generating update device(vx(:,:,:),ux(:,:,:))
   2086, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2088, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2089,   ! blockidx%x threadidx%x collapsed
       2090,   ! blockidx%x threadidx%x collapsed
   2098, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2100, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2101,   ! blockidx%x threadidx%x collapsed
   2108, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2110, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2111,   ! blockidx%x threadidx%x collapsed
   2119, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2121, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2122,   ! blockidx%x threadidx%x collapsed
       2123,   ! blockidx%x threadidx%x collapsed
   2131, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2133, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2134,   ! blockidx%x threadidx%x collapsed
   2141, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2143, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2144,   ! blockidx%x threadidx%x collapsed
uvstagtox:
   2158, Generating update self(v(:,:,:),u(:,:,:))
   2161, Generating update device(v(:,:,:),u(:,:,:))
   2164, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2166, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2167,   ! blockidx%x threadidx%x collapsed
       2168,   ! blockidx%x threadidx%x collapsed
   2176, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2178, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2179,   ! blockidx%x threadidx%x collapsed
   2186, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2188, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2189,   ! blockidx%x threadidx%x collapsed
   2197, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2199, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2200,   ! blockidx%x threadidx%x collapsed
       2201,   ! blockidx%x threadidx%x collapsed
   2209, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2211, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2212,   ! blockidx%x threadidx%x collapsed
   2219, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2221, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2222,   ! blockidx%x threadidx%x collapsed
divdamp:
   2238, Generating present(rmu(:,:),u(:,:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
       2240, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2241,   ! blockidx%x threadidx%x collapsed
       2242,   ! blockidx%x threadidx%x collapsed
   2249, Generating present(zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2251, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2252,   ! blockidx%x threadidx%x collapsed
       2253,   ! blockidx%x threadidx%x collapsed
   2261, Generating present(rmu(:,:),zdiv2(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2263, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2264,   ! blockidx%x threadidx%x collapsed
       2265,   ! blockidx%x threadidx%x collapsed
   2272, Generating present(rmv(:,:),zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2274, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2275,   ! blockidx%x threadidx%x collapsed
       2276,   ! blockidx%x threadidx%x collapsed
```

## 01/04/2022

```
pfesat:
    116, include 'pfwsat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    121, Generating enter data create(gzitak(:))
    123, Generating enter data create(gzitakh(:))
    125, Generating enter data create(p2d(:,:))
    127, Generating enter data create(deltaw(:,:,:))
    129, Generating enter data create(s(:,:,:))
    131, Generating enter data create(wx(:,:,:))
    133, Generating enter data create(zdiv2(:,:,:))
    135, Generating enter data create(wwkw(:,:,:))
    137, Generating enter data create(wz(:,:,:))
    139, Generating enter data create(wfw(:,:))
    141, Generating enter data create(p0(:,:,:))
    143, Generating enter data create(zpby(:,:))
    145, Generating enter data create(zpbw(:,:))
    147, Generating enter data create(mx2(:,:))
    149, Generating enter data create(rmu(:,:))
    151, Generating enter data create(rmv(:,:))
    153, Generating enter data create(coru(:,:))
    157, Generating enter data create(tkex(:,:,:))
    162, Generating enter data create(qen0(:,:,:),ten0(:,:,:))
    167, Generating enter data create(chiten0(:,:,:,:))
    172, Generating enter data create(vd(:,:,:))
    176, Generating enter data create(zetav(:,:,:),zetau(:,:,:))
init_moloch:
    197, Generating enter data create(mu(:,:))
    200, Generating enter data create(mx(:,:))
    202, Generating enter data create(hx(:,:))
    204, Generating enter data create(hy(:,:))
    209, Generating enter data create(ps(:,:))
    211, Generating enter data create(fmz(:,:,:))
    213, Generating enter data create(fmzf(:,:,:))
    215, Generating enter data create(pai(:,:,:))
    217, Generating enter data create(tetav(:,:,:))
    219, Generating enter data create(u(:,:,:))
    221, Generating enter data create(ux(:,:,:))
    223, Generating enter data create(v(:,:,:))
    225, Generating enter data create(vx(:,:,:))
    227, Generating enter data create(w(:,:,:))
    229, Generating enter data create(tvirt(:,:,:))
    231, Generating enter data create(zeta(:,:,:))
    233, Generating enter data create(p(:,:,:))
    235, Generating enter data create(t(:,:,:))
    237, Generating enter data create(rho(:,:,:))
    239, Generating enter data create(qx(:,:,:,:))
    241, Generating enter data create(qsat(:,:,:))
    243, Generating enter data create(qv(:,:,:))
    246, Generating enter data create(qc(:,:,:))
    251, Generating enter data create(qr(:,:,:),qi(:,:,:),qs(:,:,:))
    262, Generating enter data create(tke(:,:,:))
    266, Generating enter data create(trac(:,:,:,:))
    269, Generating update device(zeta(:,:,:),zetau(:,:,:))
    271, Generating update device(zeta(:,:,:),zetav(:,:,:))
moloch:
    315, Generating update device(pai(:,:,:),t(:,:,:))
    316, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        318, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        319,   ! blockidx%x threadidx%x collapsed
        320,   ! blockidx%x threadidx%x collapsed
    330, Generating update device(qr(:,:,:),qi(:,:,:),qc(:,:,:),qs(:,:,:),qv(:,:,:))
    331, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        333, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        334,   ! blockidx%x threadidx%x collapsed
        335,   ! blockidx%x threadidx%x collapsed
    357, Generating update device(qc(:,:,:),qv(:,:,:))
    358, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        360, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        361,   ! blockidx%x threadidx%x collapsed
        362,   ! blockidx%x threadidx%x collapsed
    370, Generating update device(qv(:,:,:))
    371, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        373, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        374,   ! blockidx%x threadidx%x collapsed
        375,   ! blockidx%x threadidx%x collapsed
    388, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        390, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        391,   ! blockidx%x threadidx%x collapsed
        392,   ! blockidx%x threadidx%x collapsed
    405, Generating present(ten0(:,:,:),qen0(:,:,:),t(:,:,:),qv(:,:,:))
         Generating implicit create(ten0$f(1:ten0$sd,1:ten0$sd,1:ten0$sd)) [if not already present]
    406, Loop is parallelizable
         Generating NVIDIA GPU code
        406,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    406, Generating present(ten0(:,:,:),t(:,:,:),qv(:,:,:),qen0(:,:,:))
         Generating implicit create(qen0$f(1:qen0$sd,1:qen0$sd,1:qen0$sd)) [if not already present]
    407, Loop is parallelizable
         Generating NVIDIA GPU code
        407,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    412, Generating update device(trac(:,:,:,:))
    413, Generating present(chiten0(:,:,:,:),trac(:,:,:,:))
         Generating implicit create(chiten0$f(1:chiten0$sd9,1:chiten0$sd9,1:chiten0$sd9,1:chiten0$sd9)) [if not already present]
    414, Loop is parallelizable
         Generating NVIDIA GPU code
        414,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(4) ! blockidx%x threadidx%x
    420, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    421, Loop is parallelizable
         Generating NVIDIA GPU code
        421,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    447, Generating present(pai(:,:,:))
         Generating implicit copyin(pf(:pf$sd49+(jce2-jce1),:pf$sd49+(ice2-ice1),:pf$sd49+pai$sd45-1)) [if not already present]
         Generating implicit create(pai$f(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    448, Loop is parallelizable
         Generating NVIDIA GPU code
        448,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    451, Generating present(pai(:,:,:))
         Generating implicit copyin(pf(:pf$sd49+(jce2-jce1),:pf$sd49+(ice2-ice1),:pf$sd49+pai$sd45-1)) [if not already present]
         Generating implicit create(pai$f725(1:jce2-jce1+1,1:ice2-ice1+1,1:pai$sd45)) [if not already present]
    452, Loop is parallelizable
         Generating NVIDIA GPU code
        452,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    467, Generating present(tvirt(:,:,:),tetav(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        469, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        470,   ! blockidx%x threadidx%x collapsed
        471,   ! blockidx%x threadidx%x collapsed
    480, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        482, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        483,   ! blockidx%x threadidx%x collapsed
        484,   ! blockidx%x threadidx%x collapsed
    492, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        494, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        495,   ! blockidx%x threadidx%x collapsed
        496,   ! blockidx%x threadidx%x collapsed
    504, Generating present(qv(:,:,:),tvirt(:,:,:),t(:,:,:))
         Generating NVIDIA GPU code
        506, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        507,   ! blockidx%x threadidx%x collapsed
        508,   ! blockidx%x threadidx%x collapsed
    518, Generating update self(ten0(:,:,:),t(:,:,:))
    526, Generating update self(trac(:,:,:,:),chiten0(:,:,:,:))
    530, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),rho(:,:,:))
         Generating NVIDIA GPU code
        532, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        533,   ! blockidx%x threadidx%x collapsed
        534,   ! blockidx%x threadidx%x collapsed
    543, Generating update device(zeta(:,:,:))
    544, Generating present(zeta(:,:,:),tvirt(:,:,:),ps(:,:),p(:,:,:))
         Generating NVIDIA GPU code
        546, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        547,   ! blockidx%x threadidx%x collapsed
    560, Generating present(p(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        562, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        563,   ! blockidx%x threadidx%x collapsed
        564,   ! blockidx%x threadidx%x collapsed
boundary:
    658, Generating update self(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    665, Generating update device(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    667, Generating update self(trac(:,:,:,:))
    669, Generating update device(trac(:,:,:,:))
    726, Generating update device(vx(:,:,:),ux(:,:,:))
filt3d:
    734, Generating present(p2d(:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
        736, !$acc loop gang ! blockidx%x
        738, !$acc loop vector(128) collapse(2) ! threadidx%x
        739,   ! threadidx%x collapsed
        746, !$acc loop vector(128) collapse(2) ! threadidx%x
        747,   ! threadidx%x collapsed
    738, Loop is parallelizable
    739, Loop is parallelizable
    746, Loop is parallelizable
    747, Loop is parallelizable
filtpai:
    759, Generating update self(pai(:,:,:))
    761, Generating update device(pai(:,:,:))
    763, Generating present(p2d(:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        765, !$acc loop gang ! blockidx%x
        767, !$acc loop vector(128) collapse(2) ! threadidx%x
        768,   ! threadidx%x collapsed
        775, !$acc loop vector(128) collapse(2) ! threadidx%x
        776,   ! threadidx%x collapsed
    767, Loop is parallelizable
    768, Loop is parallelizable
    775, Loop is parallelizable
    776, Loop is parallelizable
filttheta:
    788, Generating update self(tetav(:,:,:))
    790, Generating update device(tetav(:,:,:))
    792, Generating present(p2d(:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        794, !$acc loop gang ! blockidx%x
        796, !$acc loop vector(128) collapse(2) ! threadidx%x
        797,   ! threadidx%x collapsed
        804, !$acc loop vector(128) collapse(2) ! threadidx%x
        805,   ! threadidx%x collapsed
    796, Loop is parallelizable
    797, Loop is parallelizable
    804, Loop is parallelizable
    805, Loop is parallelizable
sound:
    837, Generating update self(tetav(:,:,:))
    839, Generating update device(tetav(:,:,:))
    846, Generating update self(u(:,:,:),v(:,:,:))
    852, Generating update device(u(:,:,:),v(:,:,:))
    854, Generating present(hy(:,:),u(:,:,:),hx(:,:),w(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
        856, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        857,   ! blockidx%x threadidx%x collapsed
    864, Generating present(w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
        866, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        867,   ! blockidx%x threadidx%x collapsed
    875, Generating present(s(:,:,:),gzitak(:),v(:,:,:),u(:,:,:),hx(:,:),hy(:,:))
         Generating NVIDIA GPU code
        877, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        878,   ! blockidx%x threadidx%x collapsed
        879,   ! blockidx%x threadidx%x collapsed
    894, Generating present(rmv(:,:),u(:,:,:),mx(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        896, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        897,   ! blockidx%x threadidx%x collapsed
        898,   ! blockidx%x threadidx%x collapsed
    913, Generating present(rmv(:,:),mx2(:,:),u(:,:,:),rmu(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        915, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        916,   ! blockidx%x threadidx%x collapsed
        917,   ! blockidx%x threadidx%x collapsed
    932, Generating update self(zdiv2(:,:,:))
    934, Generating update device(zdiv2(:,:,:))
    939, Generating present(zdiv2(:,:,:),s(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        941, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        942,   ! blockidx%x threadidx%x collapsed
        943,   ! blockidx%x threadidx%x collapsed
    955, Generating present(tetav(:,:,:),fmz(:,:,:),t(:,:,:),pai(:,:,:),qsat(:,:,:),fmzf(:,:,:),zdiv2(:,:,:),wwkw(:,:,:),ffilt(:),deltaw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
        957, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        958,   ! blockidx%x threadidx%x collapsed
    955, Generating implicit copyin(qv(jci1:jci2,ici1:ici2,k)) [if not already present]
    997, Generating present(deltaw(:,:,:),wwkw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
        999, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1000,   ! blockidx%x threadidx%x collapsed
   1009, Generating present(zdiv2(:,:,:),w(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
       1011, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1012,   ! blockidx%x threadidx%x collapsed
       1013,   ! blockidx%x threadidx%x collapsed
   1050, Generating present(zdiv2(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
       1052, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1053,   ! blockidx%x threadidx%x collapsed
       1054,   ! blockidx%x threadidx%x collapsed
   1061, Generating update self(pai(:,:,:),deltaw(:,:,:))
   1064, Generating update device(pai(:,:,:),deltaw(:,:,:))
   1068, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1070, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1071,   ! blockidx%x threadidx%x collapsed
       1072,   ! blockidx%x threadidx%x collapsed
   1089, Generating present(corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),hy(:,:))
         Generating NVIDIA GPU code
       1091, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1092,   ! blockidx%x threadidx%x collapsed
       1093,   ! blockidx%x threadidx%x collapsed
   1111, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1113, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1114,   ! blockidx%x threadidx%x collapsed
       1115,   ! blockidx%x threadidx%x collapsed
   1131, Generating present(hy(:,:),corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),mv(:,:))
         Generating NVIDIA GPU code
       1133, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1134,   ! blockidx%x threadidx%x collapsed
       1135,   ! blockidx%x threadidx%x collapsed
   1158, Generating present(fmzf(:,:,:),w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
       1160, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1161,   ! blockidx%x threadidx%x collapsed
       1162,   ! blockidx%x threadidx%x collapsed
   1168, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1170, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1171,   ! blockidx%x threadidx%x collapsed
   1176, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1178, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1179,   ! blockidx%x threadidx%x collapsed
advection:
   1193, Generating update device(ux(:,:,:),vx(:,:,:))
rdeno:
   1236, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1266, Generating present(wfw(:,:))
         Generating NVIDIA GPU code
       1267, !$acc loop vector(128) ! threadidx%x
   1267, Loop is parallelizable
   1273, Generating present(s(:,:,:),fmzf(:,:,:),pp(:,:,:),fmz(:,:,:),wz(:,:,:),wfw(:,:))
         Generating NVIDIA GPU code
       1275, !$acc loop gang ! blockidx%x
       1277, !$acc loop seq
       1279, !$acc loop vector(128) ! threadidx%x
       1302, !$acc loop vector(128) ! threadidx%x
       1308, !$acc loop seq
       1310, !$acc loop vector(128) ! threadidx%x
   1277, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1279, Loop is parallelizable
   1302, Loop is parallelizable
   1308, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1310, Loop is parallelizable
   1327, Generating present(fmz(:,:,:),wfw(:,:),wz(:,:,:),s(:,:,:),fmzf(:,:,:))
         Generating NVIDIA GPU code
       1329, !$acc loop gang ! blockidx%x
       1331, !$acc loop seq
       1333, !$acc loop vector(128) ! threadidx%x
       1356, !$acc loop vector(128) ! threadidx%x
       1362, !$acc loop seq
       1364, !$acc loop vector(128) ! threadidx%x
   1331, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1333, Loop is parallelizable
   1356, Loop is parallelizable
   1362, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1364, Loop is parallelizable
   1382, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1383, !$acc loop seq
       1384, !$acc loop vector(128) ! threadidx%x
   1383, Loop is parallelizable
   1384, Loop is parallelizable
   1391, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1392, !$acc loop seq
       1393, !$acc loop vector(128) ! threadidx%x
   1392, Loop is parallelizable
   1393, Loop is parallelizable
   1400, Generating update self(wz(:,:,:))
   1402, Generating update device(wz(:,:,:))
   1408, Generating present(pp(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx(:,:),p0(:,:,:))
         Generating NVIDIA GPU code
       1410, !$acc loop gang ! blockidx%x
       1412, !$acc loop seq
       1414, !$acc loop vector(128) ! threadidx%x
       1435, !$acc loop seq
       1437, !$acc loop vector(128) ! threadidx%x
   1412, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1414, Loop is parallelizable
   1435, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1437, Loop is parallelizable
   1459, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1460, !$acc loop seq
       1461, !$acc loop vector(128) ! threadidx%x
   1460, Loop is parallelizable
   1461, Loop is parallelizable
   1469, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1470, !$acc loop seq
       1471, !$acc loop vector(128) ! threadidx%x
   1470, Loop is parallelizable
   1471, Loop is parallelizable
   1478, Generating update self(p0(:,:,:))
   1480, Generating update device(p0(:,:,:))
   1484, Generating present(p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),pp(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1486, !$acc loop gang ! blockidx%x
       1488, !$acc loop vector(128) ! threadidx%x
       1490, !$acc loop seq
       1511, !$acc loop vector(128) ! threadidx%x
       1513, !$acc loop seq
   1488, Loop is parallelizable
   1511, Loop is parallelizable
   1537, Generating present(pp(:,:,:),p0(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1539, !$acc loop gang ! blockidx%x
       1541, !$acc loop seq
       1543, !$acc loop vector(128) ! threadidx%x
       1563, !$acc loop seq
       1565, !$acc loop vector(128) ! threadidx%x
   1537, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1541, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1543, Loop is parallelizable
   1563, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1565, Loop is parallelizable
   1586, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1588, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1589,   ! blockidx%x threadidx%x collapsed
   1597, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1599, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1600,   ! blockidx%x threadidx%x collapsed
   1607, Generating update self(p0(:,:,:))
   1609, Generating update device(p0(:,:,:))
   1613, Generating present(pp(:,:,:),p0(:,:,:),zpbw(:,:),u(:,:,:),rmu(:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1615, !$acc loop gang ! blockidx%x
       1617, !$acc loop vector(128) ! threadidx%x
       1619, !$acc loop seq
       1640, !$acc loop vector(128) ! threadidx%x
       1642, !$acc loop seq
   1613, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1617, Loop is parallelizable
   1640, Loop is parallelizable
wstagtox:
   1944, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1946, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1947,   ! blockidx%x threadidx%x collapsed
       1948,   ! blockidx%x threadidx%x collapsed
   1955, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1957, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1958,   ! blockidx%x threadidx%x collapsed
xtowstag:
   1972, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1974, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1975,   ! blockidx%x threadidx%x collapsed
       1976,   ! blockidx%x threadidx%x collapsed
   1983, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1985, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1986,   ! blockidx%x threadidx%x collapsed
xtoustag:
   2000, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2002, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2003,   ! blockidx%x threadidx%x collapsed
       2004,   ! blockidx%x threadidx%x collapsed
   2012, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2014, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2015,   ! blockidx%x threadidx%x collapsed
   2022, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2024, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2025,   ! blockidx%x threadidx%x collapsed
xtovstag:
   2039, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2041, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2042,   ! blockidx%x threadidx%x collapsed
       2043,   ! blockidx%x threadidx%x collapsed
   2051, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2053, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2054,   ! blockidx%x threadidx%x collapsed
   2061, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2063, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2064,   ! blockidx%x threadidx%x collapsed
xtouvstag:
   2078, Generating update self(vx(:,:,:),ux(:,:,:))
   2081, Generating update device(vx(:,:,:),ux(:,:,:))
   2084, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2086, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2087,   ! blockidx%x threadidx%x collapsed
       2088,   ! blockidx%x threadidx%x collapsed
   2096, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2098, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2099,   ! blockidx%x threadidx%x collapsed
   2106, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2108, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2109,   ! blockidx%x threadidx%x collapsed
   2117, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2119, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2120,   ! blockidx%x threadidx%x collapsed
       2121,   ! blockidx%x threadidx%x collapsed
   2129, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2131, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2132,   ! blockidx%x threadidx%x collapsed
   2139, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2141, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2142,   ! blockidx%x threadidx%x collapsed
uvstagtox:
   2156, Generating update self(v(:,:,:),u(:,:,:))
   2159, Generating update device(v(:,:,:),u(:,:,:))
   2162, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2164, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2165,   ! blockidx%x threadidx%x collapsed
       2166,   ! blockidx%x threadidx%x collapsed
   2174, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2176, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2177,   ! blockidx%x threadidx%x collapsed
   2184, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2186, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2187,   ! blockidx%x threadidx%x collapsed
   2195, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2197, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2198,   ! blockidx%x threadidx%x collapsed
       2199,   ! blockidx%x threadidx%x collapsed
   2207, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2209, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2210,   ! blockidx%x threadidx%x collapsed
   2217, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2219, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2220,   ! blockidx%x threadidx%x collapsed
divdamp:
   2236, Generating present(rmu(:,:),u(:,:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
       2238, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2239,   ! blockidx%x threadidx%x collapsed
       2240,   ! blockidx%x threadidx%x collapsed
   2247, Generating present(zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2249, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2250,   ! blockidx%x threadidx%x collapsed
       2251,   ! blockidx%x threadidx%x collapsed
   2259, Generating present(rmu(:,:),zdiv2(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2261, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2262,   ! blockidx%x threadidx%x collapsed
       2263,   ! blockidx%x threadidx%x collapsed
   2270, Generating present(rmv(:,:),zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2272, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2273,   ! blockidx%x threadidx%x collapsed
       2274,   ! blockidx%x threadidx%x collapsed
```

## 31/03/2022

```
pfesat:
    116, include 'pfwsat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    121, Generating enter data create(gzitak(:))
    123, Generating enter data create(gzitakh(:))
    125, Generating enter data create(p2d(:,:))
    127, Generating enter data create(deltaw(:,:,:))
    129, Generating enter data create(s(:,:,:))
    131, Generating enter data create(wx(:,:,:))
    133, Generating enter data create(zdiv2(:,:,:))
    135, Generating enter data create(wwkw(:,:,:))
    137, Generating enter data create(wz(:,:,:))
    139, Generating enter data create(wfw(:,:))
    141, Generating enter data create(p0(:,:,:))
    143, Generating enter data create(zpby(:,:))
    145, Generating enter data create(zpbw(:,:))
    147, Generating enter data create(mx2(:,:))
    149, Generating enter data create(rmu(:,:))
    151, Generating enter data create(rmv(:,:))
    153, Generating enter data create(coru(:,:))
    157, Generating enter data create(tkex(:,:,:))
    162, Generating enter data create(qen0(:,:,:),ten0(:,:,:))
    171, Generating enter data create(vd(:,:,:))
    175, Generating enter data create(zetav(:,:,:),zetau(:,:,:))
init_moloch:
    196, Generating enter data create(mu(:,:))
    199, Generating enter data create(mx(:,:))
    201, Generating enter data create(hx(:,:))
    203, Generating enter data create(hy(:,:))
    209, Generating enter data create(fmz(:,:,:))
    211, Generating enter data create(fmzf(:,:,:))
    213, Generating enter data create(pai(:,:,:))
    215, Generating enter data create(tetav(:,:,:))
    217, Generating enter data create(u(:,:,:))
    219, Generating enter data create(ux(:,:,:))
    221, Generating enter data create(v(:,:,:))
    223, Generating enter data create(vx(:,:,:))
    225, Generating enter data create(w(:,:,:))
    227, Generating enter data create(tvirt(:,:,:))
    229, Generating enter data create(zeta(:,:,:))
    231, Generating enter data create(p(:,:,:))
    233, Generating enter data create(t(:,:,:))
    236, Generating enter data create(qx(:,:,:,:))
    238, Generating enter data create(qsat(:,:,:))
    240, Generating enter data create(qv(:,:,:))
    243, Generating enter data create(qc(:,:,:))
    248, Generating enter data create(qr(:,:,:),qi(:,:,:),qs(:,:,:))
    259, Generating enter data create(tke(:,:,:))
    263, Generating enter data create(trac(:,:,:,:))
    266, Generating update device(zeta(:,:,:),zetau(:,:,:))
    268, Generating update device(zetav(:,:,:),zeta(:,:,:))
moloch:
    313, Generating update device(pai(:,:,:),t(:,:,:))
    315, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        316, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        317,   ! blockidx%x threadidx%x collapsed
        318,   ! blockidx%x threadidx%x collapsed
    326, Generating update device(qc(:,:,:))
    328, Generating update device(qr(:,:,:),qi(:,:,:),qs(:,:,:),qv(:,:,:))
    329, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        330, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        331,   ! blockidx%x threadidx%x collapsed
        332,   ! blockidx%x threadidx%x collapsed
    351, Generating update device(qv(:,:,:))
    352, Generating present(t(:,:,:),tvirt(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        353, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        354,   ! blockidx%x threadidx%x collapsed
        355,   ! blockidx%x threadidx%x collapsed
    362, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        363, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        364,   ! blockidx%x threadidx%x collapsed
        365,   ! blockidx%x threadidx%x collapsed
    377, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        378, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        379,   ! blockidx%x threadidx%x collapsed
        380,   ! blockidx%x threadidx%x collapsed
    392, Generating present(ten0(:,:,:),qen0(:,:,:),t(:,:,:),qv(:,:,:))
         Generating implicit create(ten0$f(1:ten0$sd,1:ten0$sd,1:ten0$sd)) [if not already present]
    393, Loop is parallelizable
         Generating NVIDIA GPU code
        393,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    393, Generating present(ten0(:,:,:),t(:,:,:),qv(:,:,:),qen0(:,:,:))
         Generating implicit create(qen0$f(1:qen0$sd,1:qen0$sd,1:qen0$sd)) [if not already present]
    394, Loop is parallelizable
         Generating NVIDIA GPU code
        394,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    404, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    405, Loop is parallelizable
         Generating NVIDIA GPU code
        405,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
boundary:
    610, Generating update self(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    617, Generating update device(ps(:,:),qv(:,:,:),v(:,:,:),u(:,:,:),t(:,:,:),pai(:,:,:))
    619, Generating update self(trac(:,:,:,:))
    621, Generating update device(trac(:,:,:,:))
    678, Generating update device(vx(:,:,:),ux(:,:,:))
filt3d:
    686, Generating present(p2d(:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
        688, !$acc loop gang ! blockidx%x
        690, !$acc loop vector(128) collapse(2) ! threadidx%x
        691,   ! threadidx%x collapsed
        698, !$acc loop vector(128) collapse(2) ! threadidx%x
        699,   ! threadidx%x collapsed
    690, Loop is parallelizable
    691, Loop is parallelizable
    698, Loop is parallelizable
    699, Loop is parallelizable
filtpai:
    711, Generating update self(pai(:,:,:))
    713, Generating update device(pai(:,:,:))
    715, Generating present(p2d(:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        717, !$acc loop gang ! blockidx%x
        719, !$acc loop vector(128) collapse(2) ! threadidx%x
        720,   ! threadidx%x collapsed
        727, !$acc loop vector(128) collapse(2) ! threadidx%x
        728,   ! threadidx%x collapsed
    719, Loop is parallelizable
    720, Loop is parallelizable
    727, Loop is parallelizable
    728, Loop is parallelizable
filttheta:
    740, Generating update self(tetav(:,:,:))
    742, Generating update device(tetav(:,:,:))
    744, Generating present(p2d(:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        746, !$acc loop gang ! blockidx%x
        748, !$acc loop vector(128) collapse(2) ! threadidx%x
        749,   ! threadidx%x collapsed
        756, !$acc loop vector(128) collapse(2) ! threadidx%x
        757,   ! threadidx%x collapsed
    748, Loop is parallelizable
    749, Loop is parallelizable
    756, Loop is parallelizable
    757, Loop is parallelizable
sound:
    789, Generating update self(tetav(:,:,:))
    791, Generating update device(tetav(:,:,:))
    798, Generating update self(u(:,:,:),v(:,:,:))
    804, Generating update device(u(:,:,:),v(:,:,:))
    806, Generating present(hy(:,:),u(:,:,:),hx(:,:),w(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
        808, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        809,   ! blockidx%x threadidx%x collapsed
    816, Generating present(w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
        818, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        819,   ! blockidx%x threadidx%x collapsed
    827, Generating present(s(:,:,:),gzitak(:),v(:,:,:),u(:,:,:),hx(:,:),hy(:,:))
         Generating NVIDIA GPU code
        829, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        830,   ! blockidx%x threadidx%x collapsed
        831,   ! blockidx%x threadidx%x collapsed
    846, Generating present(rmv(:,:),u(:,:,:),mx(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        848, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        849,   ! blockidx%x threadidx%x collapsed
        850,   ! blockidx%x threadidx%x collapsed
    865, Generating present(rmv(:,:),mx2(:,:),u(:,:,:),rmu(:,:),zdiv2(:,:,:),v(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        867, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        868,   ! blockidx%x threadidx%x collapsed
        869,   ! blockidx%x threadidx%x collapsed
    884, Generating update self(zdiv2(:,:,:))
    886, Generating update device(zdiv2(:,:,:))
    891, Generating present(zdiv2(:,:,:),s(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        893, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        894,   ! blockidx%x threadidx%x collapsed
        895,   ! blockidx%x threadidx%x collapsed
    907, Generating present(tetav(:,:,:),fmz(:,:,:),t(:,:,:),pai(:,:,:),qsat(:,:,:),fmzf(:,:,:),zdiv2(:,:,:),wwkw(:,:,:),ffilt(:),deltaw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
        909, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        910,   ! blockidx%x threadidx%x collapsed
    907, Generating implicit copyin(qv(jci1:jci2,ici1:ici2,k)) [if not already present]
    949, Generating present(deltaw(:,:,:),wwkw(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
        951, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        952,   ! blockidx%x threadidx%x collapsed
    961, Generating present(zdiv2(:,:,:),w(:,:,:),fmz(:,:,:))
         Generating NVIDIA GPU code
        963, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        964,   ! blockidx%x threadidx%x collapsed
        965,   ! blockidx%x threadidx%x collapsed
   1002, Generating present(zdiv2(:,:,:),pai(:,:,:))
         Generating NVIDIA GPU code
       1004, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1005,   ! blockidx%x threadidx%x collapsed
       1006,   ! blockidx%x threadidx%x collapsed
   1013, Generating update self(pai(:,:,:),deltaw(:,:,:))
   1016, Generating update device(pai(:,:,:),deltaw(:,:,:))
   1020, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1022, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1023,   ! blockidx%x threadidx%x collapsed
       1024,   ! blockidx%x threadidx%x collapsed
   1041, Generating present(corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),hy(:,:))
         Generating NVIDIA GPU code
       1043, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1044,   ! blockidx%x threadidx%x collapsed
       1045,   ! blockidx%x threadidx%x collapsed
   1063, Generating present(hx(:,:),coru(:,:),pai(:,:,:),vd(:,:,:),u(:,:,:),tetav(:,:,:),gzitakh(:),deltaw(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1065, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1066,   ! blockidx%x threadidx%x collapsed
       1067,   ! blockidx%x threadidx%x collapsed
   1083, Generating present(hy(:,:),corv(:,:),pai(:,:,:),tetav(:,:,:),v(:,:,:),ud(:,:,:),gzitakh(:),deltaw(:,:,:),mv(:,:))
         Generating NVIDIA GPU code
       1085, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1086,   ! blockidx%x threadidx%x collapsed
       1087,   ! blockidx%x threadidx%x collapsed
   1110, Generating present(fmzf(:,:,:),w(:,:,:),s(:,:,:))
         Generating NVIDIA GPU code
       1112, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1113,   ! blockidx%x threadidx%x collapsed
       1114,   ! blockidx%x threadidx%x collapsed
   1120, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1122, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1123,   ! blockidx%x threadidx%x collapsed
   1128, Generating present(s(:,:,:))
         Generating NVIDIA GPU code
       1130, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1131,   ! blockidx%x threadidx%x collapsed
advection:
   1145, Generating update device(ux(:,:,:),vx(:,:,:))
rdeno:
   1188, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1218, Generating present(wfw(:,:))
         Generating NVIDIA GPU code
       1219, !$acc loop vector(128) ! threadidx%x
   1219, Loop is parallelizable
   1225, Generating present(s(:,:,:),fmzf(:,:,:),pp(:,:,:),fmz(:,:,:),wz(:,:,:),wfw(:,:))
         Generating NVIDIA GPU code
       1227, !$acc loop gang ! blockidx%x
       1229, !$acc loop seq
       1231, !$acc loop vector(128) ! threadidx%x
       1254, !$acc loop vector(128) ! threadidx%x
       1260, !$acc loop seq
       1262, !$acc loop vector(128) ! threadidx%x
   1229, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1231, Loop is parallelizable
   1254, Loop is parallelizable
   1260, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1262, Loop is parallelizable
   1279, Generating present(fmz(:,:,:),wfw(:,:),wz(:,:,:),s(:,:,:),fmzf(:,:,:))
         Generating NVIDIA GPU code
       1281, !$acc loop gang ! blockidx%x
       1283, !$acc loop seq
       1285, !$acc loop vector(128) ! threadidx%x
       1308, !$acc loop vector(128) ! threadidx%x
       1314, !$acc loop seq
       1316, !$acc loop vector(128) ! threadidx%x
   1283, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1285, Loop is parallelizable
   1308, Loop is parallelizable
   1314, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1316, Loop is parallelizable
   1334, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1335, !$acc loop seq
       1336, !$acc loop vector(128) ! threadidx%x
   1335, Loop is parallelizable
   1336, Loop is parallelizable
   1343, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1344, !$acc loop seq
       1345, !$acc loop vector(128) ! threadidx%x
   1344, Loop is parallelizable
   1345, Loop is parallelizable
   1352, Generating update self(wz(:,:,:))
   1354, Generating update device(wz(:,:,:))
   1360, Generating present(pp(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx(:,:),p0(:,:,:))
         Generating NVIDIA GPU code
       1362, !$acc loop gang ! blockidx%x
       1364, !$acc loop seq
       1366, !$acc loop vector(128) ! threadidx%x
       1387, !$acc loop seq
       1389, !$acc loop vector(128) ! threadidx%x
   1364, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1366, Loop is parallelizable
   1387, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1389, Loop is parallelizable
   1411, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1412, !$acc loop seq
       1413, !$acc loop vector(128) ! threadidx%x
   1412, Loop is parallelizable
   1413, Loop is parallelizable
   1421, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1422, !$acc loop seq
       1423, !$acc loop vector(128) ! threadidx%x
   1422, Loop is parallelizable
   1423, Loop is parallelizable
   1430, Generating update self(p0(:,:,:))
   1432, Generating update device(p0(:,:,:))
   1436, Generating present(p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),pp(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1438, !$acc loop gang ! blockidx%x
       1440, !$acc loop vector(128) ! threadidx%x
       1442, !$acc loop seq
       1463, !$acc loop vector(128) ! threadidx%x
       1465, !$acc loop seq
   1440, Loop is parallelizable
   1463, Loop is parallelizable
   1489, Generating present(pp(:,:,:),p0(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1491, !$acc loop gang ! blockidx%x
       1493, !$acc loop seq
       1495, !$acc loop vector(128) ! threadidx%x
       1515, !$acc loop seq
       1517, !$acc loop vector(128) ! threadidx%x
   1489, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1493, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1495, Loop is parallelizable
   1515, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1517, Loop is parallelizable
   1538, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1540, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1541,   ! blockidx%x threadidx%x collapsed
   1549, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1551, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1552,   ! blockidx%x threadidx%x collapsed
   1559, Generating update self(p0(:,:,:))
   1561, Generating update device(p0(:,:,:))
   1565, Generating present(pp(:,:,:),p0(:,:,:),zpbw(:,:),u(:,:,:),rmu(:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1567, !$acc loop gang ! blockidx%x
       1569, !$acc loop vector(128) ! threadidx%x
       1571, !$acc loop seq
       1592, !$acc loop vector(128) ! threadidx%x
       1594, !$acc loop seq
   1565, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1569, Loop is parallelizable
   1592, Loop is parallelizable
wstagtox:
   1896, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1898, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1899,   ! blockidx%x threadidx%x collapsed
       1900,   ! blockidx%x threadidx%x collapsed
   1907, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1909, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1910,   ! blockidx%x threadidx%x collapsed
xtowstag:
   1924, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1926, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1927,   ! blockidx%x threadidx%x collapsed
       1928,   ! blockidx%x threadidx%x collapsed
   1935, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1937, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1938,   ! blockidx%x threadidx%x collapsed
xtoustag:
   1952, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1954, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1955,   ! blockidx%x threadidx%x collapsed
       1956,   ! blockidx%x threadidx%x collapsed
   1964, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1966, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1967,   ! blockidx%x threadidx%x collapsed
   1974, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1976, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1977,   ! blockidx%x threadidx%x collapsed
xtovstag:
   1991, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       1993, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1994,   ! blockidx%x threadidx%x collapsed
       1995,   ! blockidx%x threadidx%x collapsed
   2003, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2005, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2006,   ! blockidx%x threadidx%x collapsed
   2013, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2015, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2016,   ! blockidx%x threadidx%x collapsed
xtouvstag:
   2030, Generating update self(vx(:,:,:),ux(:,:,:))
   2033, Generating update device(vx(:,:,:),ux(:,:,:))
   2036, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2038, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2039,   ! blockidx%x threadidx%x collapsed
       2040,   ! blockidx%x threadidx%x collapsed
   2048, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2050, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2051,   ! blockidx%x threadidx%x collapsed
   2058, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2060, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2061,   ! blockidx%x threadidx%x collapsed
   2069, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2071, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2072,   ! blockidx%x threadidx%x collapsed
       2073,   ! blockidx%x threadidx%x collapsed
   2081, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2083, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2084,   ! blockidx%x threadidx%x collapsed
   2091, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2093, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2094,   ! blockidx%x threadidx%x collapsed
uvstagtox:
   2108, Generating update self(v(:,:,:),u(:,:,:))
   2111, Generating update device(v(:,:,:),u(:,:,:))
   2114, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2116, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2117,   ! blockidx%x threadidx%x collapsed
       2118,   ! blockidx%x threadidx%x collapsed
   2126, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2128, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2129,   ! blockidx%x threadidx%x collapsed
   2136, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2138, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2139,   ! blockidx%x threadidx%x collapsed
   2147, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2149, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2150,   ! blockidx%x threadidx%x collapsed
       2151,   ! blockidx%x threadidx%x collapsed
   2159, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2161, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2162,   ! blockidx%x threadidx%x collapsed
   2169, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2171, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2172,   ! blockidx%x threadidx%x collapsed
divdamp:
   2188, Generating present(rmu(:,:),u(:,:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
       2190, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2191,   ! blockidx%x threadidx%x collapsed
       2192,   ! blockidx%x threadidx%x collapsed
   2199, Generating present(zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2201, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2202,   ! blockidx%x threadidx%x collapsed
       2203,   ! blockidx%x threadidx%x collapsed
   2211, Generating present(rmu(:,:),zdiv2(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2213, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2214,   ! blockidx%x threadidx%x collapsed
       2215,   ! blockidx%x threadidx%x collapsed
   2222, Generating present(rmv(:,:),zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2224, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2225,   ! blockidx%x threadidx%x collapsed
       2226,   ! blockidx%x threadidx%x collapsed
```

## 30/03/2022

```
pfesat:
    116, include 'pfwsat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    123, Generating enter data create(p2d(:,:))
    126, Generating enter data create(s(:,:,:))
    128, Generating enter data create(wx(:,:,:))
    130, Generating enter data create(zdiv2(:,:,:))
    133, Generating enter data create(wz(:,:,:))
    135, Generating enter data create(wfw(:,:))
    137, Generating enter data create(p0(:,:,:))
    139, Generating enter data create(zpby(:,:))
    141, Generating enter data create(zpbw(:,:))
    143, Generating enter data create(mx2(:,:))
    145, Generating enter data create(rmu(:,:))
    147, Generating enter data create(rmv(:,:))
    152, Generating enter data create(tkex(:,:,:))
    157, Generating enter data create(qen0(:,:,:),ten0(:,:,:))
    169, Generating enter data create(zetav(:,:,:),zetau(:,:,:))
init_moloch:
    190, Generating enter data create(mu(:,:))
    193, Generating enter data create(mx(:,:))
    201, Generating enter data create(fmz(:,:,:))
    203, Generating enter data create(fmzf(:,:,:))
    205, Generating enter data create(pai(:,:,:))
    207, Generating enter data create(tetav(:,:,:))
    209, Generating enter data create(u(:,:,:))
    211, Generating enter data create(ux(:,:,:))
    213, Generating enter data create(v(:,:,:))
    215, Generating enter data create(vx(:,:,:))
    217, Generating enter data create(w(:,:,:))
    219, Generating enter data create(tvirt(:,:,:))
    221, Generating enter data create(zeta(:,:,:))
    223, Generating enter data create(p(:,:,:))
    225, Generating enter data create(t(:,:,:))
    228, Generating enter data create(qx(:,:,:,:))
    230, Generating enter data create(qsat(:,:,:))
    232, Generating enter data create(qv(:,:,:))
    235, Generating enter data create(qc(:,:,:))
    240, Generating enter data create(qr(:,:,:),qi(:,:,:),qs(:,:,:))
    251, Generating enter data create(tke(:,:,:))
    255, Generating enter data create(trac(:,:,:,:))
    258, Generating update device(zeta(:,:,:),zetau(:,:,:))
    260, Generating update device(zetav(:,:,:),zeta(:,:,:))
moloch:
    305, Generating update device(pai(:,:,:),t(:,:,:))
    307, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        308, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        309,   ! blockidx%x threadidx%x collapsed
        310,   ! blockidx%x threadidx%x collapsed
    318, Generating update device(qc(:,:,:))
    320, Generating update device(qr(:,:,:),qi(:,:,:),qs(:,:,:),qv(:,:,:))
    321, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        322, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        323,   ! blockidx%x threadidx%x collapsed
        324,   ! blockidx%x threadidx%x collapsed
    343, Generating update device(qv(:,:,:))
    344, Generating present(t(:,:,:),tvirt(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        345, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        346,   ! blockidx%x threadidx%x collapsed
        347,   ! blockidx%x threadidx%x collapsed
    354, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        355, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        356,   ! blockidx%x threadidx%x collapsed
        357,   ! blockidx%x threadidx%x collapsed
    369, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        370, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        371,   ! blockidx%x threadidx%x collapsed
        372,   ! blockidx%x threadidx%x collapsed
    384, Generating present(ten0(:,:,:),qen0(:,:,:),t(:,:,:),qv(:,:,:))
         Generating implicit create(ten0$f(1:ten0$sd,1:ten0$sd,1:ten0$sd)) [if not already present]
    385, Loop is parallelizable
         Generating NVIDIA GPU code
        385,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    385, Generating present(ten0(:,:,:),t(:,:,:),qv(:,:,:),qen0(:,:,:))
         Generating implicit create(qen0$f(1:qen0$sd,1:qen0$sd,1:qen0$sd)) [if not already present]
    386, Loop is parallelizable
         Generating NVIDIA GPU code
        386,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    396, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    397, Loop is parallelizable
         Generating NVIDIA GPU code
        397,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
boundary:
    666, Generating update device(vx(:,:,:),ux(:,:,:))
filt3d:
    674, Generating present(p2d(:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
        676, !$acc loop gang ! blockidx%x
        678, !$acc loop vector(128) collapse(2) ! threadidx%x
        679,   ! threadidx%x collapsed
        686, !$acc loop vector(128) collapse(2) ! threadidx%x
        687,   ! threadidx%x collapsed
    678, Loop is parallelizable
    679, Loop is parallelizable
    686, Loop is parallelizable
    687, Loop is parallelizable
filtpai:
    699, Generating update self(pai(:,:,:))
    701, Generating update device(pai(:,:,:))
    703, Generating present(p2d(:,:),pai(:,:,:))
         Generating NVIDIA GPU code
        705, !$acc loop gang ! blockidx%x
        707, !$acc loop vector(128) collapse(2) ! threadidx%x
        708,   ! threadidx%x collapsed
        715, !$acc loop vector(128) collapse(2) ! threadidx%x
        716,   ! threadidx%x collapsed
    707, Loop is parallelizable
    708, Loop is parallelizable
    715, Loop is parallelizable
    716, Loop is parallelizable
filttheta:
    728, Generating update self(tetav(:,:,:))
    730, Generating update device(tetav(:,:,:))
    732, Generating present(p2d(:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        734, !$acc loop gang ! blockidx%x
        736, !$acc loop vector(128) collapse(2) ! threadidx%x
        737,   ! threadidx%x collapsed
        744, !$acc loop vector(128) collapse(2) ! threadidx%x
        745,   ! threadidx%x collapsed
    736, Loop is parallelizable
    737, Loop is parallelizable
    744, Loop is parallelizable
    745, Loop is parallelizable
sound:
    790, Generating NVIDIA GPU code
        791, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        792,   ! blockidx%x threadidx%x collapsed
    790, Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,kz)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
         Generating implicit copyin(u(jci1:jci2+1,ici1:ici2,kz),hx(jci1:jci2+1,ici1:ici2),hy(jci1:jci2,ici1:ici2+1)) [if not already present]
    799, Generating NVIDIA GPU code
        800, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        801,   ! blockidx%x threadidx%x collapsed
    799, Generating implicit copyin(w(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
         Generating implicit copyout(s(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
    809, Generating NVIDIA GPU code
        810, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        811,   ! blockidx%x threadidx%x collapsed
        812,   ! blockidx%x threadidx%x collapsed
    809, Generating implicit copyin(gzitak(2:kz)) [if not already present]
         Generating implicit copy(s(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
         Generating implicit copyin(hx(jci1:jci2+1,ici1:ici2),v(jci1:jci2,ici1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),hy(jci1:jci2,ici1:ici2+1)) [if not already present]
    827, Generating NVIDIA GPU code
        828, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        829,   ! blockidx%x threadidx%x collapsed
        830,   ! blockidx%x threadidx%x collapsed
    827, Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,1:kz)) [if not already present]
         Generating implicit copyout(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(fmz(jci1-1:jci2+1,ici1-1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),mx(jci1:jci2,ici1:ici2),rmv(jci1:jci2,ici1:ici2+1)) [if not already present]
    845, Generating NVIDIA GPU code
        846, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        847,   ! blockidx%x threadidx%x collapsed
        848,   ! blockidx%x threadidx%x collapsed
    845, Generating implicit copyout(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,1:kz),fmz(jci1-1:jci2+1,ici1-1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),rmu(jci1:jci2+1,ici1:ici2),mx2(jci1:jci2,ici1:ici2),rmv(jci1:jci2,ici1:ici2+1)) [if not already present]
    864, Generating update device(zdiv2(:,:,:))
    867, Generating update device(zdiv2(:,:,:))
    870, Generating NVIDIA GPU code
        871, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        872,   ! blockidx%x threadidx%x collapsed
        873,   ! blockidx%x threadidx%x collapsed
    870, Generating implicit copyin(fmz(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(s(jci1:jci2,ici1:ici2,1:kz+1)) [if not already present]
    884, Generating NVIDIA GPU code
        885, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        886,   ! blockidx%x threadidx%x collapsed
    884, Generating implicit allocate(wwkw(jci1:jci2,ici1:ici2,k:k+1)) [if not already present]
         Generating implicit copyout(wwkw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(w(jci1:jci2,ici1:ici2,k:k+1)) [if not already present]
         Generating implicit copyin(ffilt(k)) [if not already present]
         Generating implicit copy(deltaw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(zdiv2(jci1:jci2,ici1:ici2,k-1:k),tetav(jci1:jci2,ici1:ici2,k-1:k),qv(jci1:jci2,ici1:ici2,k),fmzf(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(wwkw(jci1:jci2,ici1:ici2,k+1)) [if not already present]
         Generating implicit copyin(t(jci1:jci2,ici1:ici2,k-1),fmz(jci1:jci2,ici1:ici2,k-1:k),qsat(jci1:jci2,ici1:ici2,k-1:k),pai(jci1:jci2,ici1:ici2,k-1:k)) [if not already present]
    925, Generating NVIDIA GPU code
        926, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        927,   ! blockidx%x threadidx%x collapsed
    925, Generating implicit copyin(w(jci1:jci2,ici1:ici2,k-1:k)) [if not already present]
         Generating implicit copyin(wwkw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copy(deltaw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,k)) [if not already present]
    936, Generating NVIDIA GPU code
        937, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        938,   ! blockidx%x threadidx%x collapsed
        939,   ! blockidx%x threadidx%x collapsed
    936, Generating implicit copy(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(w(jci1:jci2,ici1:ici2,1:kz+1),fmz(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
    973, Generating NVIDIA GPU code
        974, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        975,   ! blockidx%x threadidx%x collapsed
        976,   ! blockidx%x threadidx%x collapsed
    973, Generating implicit copyin(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(pai(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
    988, Generating NVIDIA GPU code
        989, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        990,   ! blockidx%x threadidx%x collapsed
        991,   ! blockidx%x threadidx%x collapsed
    988, Generating implicit copyin(hx(jdi1:jdi2,ici1:ici2),coru(jdi1:jdi2,ici1:ici2),pai(jdi1-1:jdi2,ici1:ici2,1:kz),vd(jdi1-1:jdi2,ici1:ici2+1,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(tetav(jdi1-1:jdi2,ici1:ici2,1:kz),deltaw(jdi1-1:jdi2,ici1:ici2,1:kz+1),gzitakh(1:kz),mu(jdi1:jdi2,ici1:ici2)) [if not already present]
   1008, Generating NVIDIA GPU code
       1009, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1010,   ! blockidx%x threadidx%x collapsed
       1011,   ! blockidx%x threadidx%x collapsed
   1008, Generating implicit copyin(corv(jci1:jci2,idi1:idi2),pai(jci1:jci2,idi1-1:idi2,1:kz),tetav(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
         Generating implicit copyin(ud(jci1:jci2+1,idi1-1:idi2,1:kz),deltaw(jci1:jci2,idi1-1:idi2,1:kz+1),gzitakh(1:kz),hy(jci1:jci2,idi1:idi2)) [if not already present]
   1029, Generating NVIDIA GPU code
       1030, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1031,   ! blockidx%x threadidx%x collapsed
       1032,   ! blockidx%x threadidx%x collapsed
   1029, Generating implicit copyin(hx(jdi1:jdi2,ici1:ici2),coru(jdi1:jdi2,ici1:ici2),pai(jdi1-1:jdi2,ici1:ici2,1:kz),vd(jdi1-1:jdi2,ici1:ici2+1,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(tetav(jdi1-1:jdi2,ici1:ici2,1:kz),deltaw(jdi1-1:jdi2,ici1:ici2,1:kz+1),gzitakh(1:kz),mu(jdi1:jdi2,ici1:ici2)) [if not already present]
   1048, Generating NVIDIA GPU code
       1049, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1050,   ! blockidx%x threadidx%x collapsed
       1051,   ! blockidx%x threadidx%x collapsed
   1048, Generating implicit copyin(hy(jci1:jci2,idi1:idi2),corv(jci1:jci2,idi1:idi2),pai(jci1:jci2,idi1-1:idi2,1:kz),tetav(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
         Generating implicit copyin(ud(jci1:jci2+1,idi1-1:idi2,1:kz),deltaw(jci1:jci2,idi1-1:idi2,1:kz+1),gzitakh(1:kz),mv(jci1:jci2,idi1:idi2)) [if not already present]
   1074, Generating NVIDIA GPU code
       1075, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1076,   ! blockidx%x threadidx%x collapsed
       1077,   ! blockidx%x threadidx%x collapsed
   1074, Generating implicit copyin(fmzf(jci1:jci2,ici1:ici2,2:kz),w(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
         Generating implicit copy(s(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
   1083, Generating NVIDIA GPU code
       1084, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1085,   ! blockidx%x threadidx%x collapsed
   1083, Generating implicit copyout(s(jci1:jci2,ici1:ici2,1)) [if not already present]
   1090, Generating NVIDIA GPU code
       1091, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1092,   ! blockidx%x threadidx%x collapsed
   1090, Generating implicit copyout(s(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
advection:
   1106, Generating update device(ux(:,:,:),vx(:,:,:))
rdeno:
   1149, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1179, Generating present(wfw(:,:))
         Generating NVIDIA GPU code
       1180, !$acc loop vector(128) ! threadidx%x
   1180, Loop is parallelizable
   1186, Generating present(s(:,:,:),fmzf(:,:,:),pp(:,:,:),fmz(:,:,:),wfw(:,:),wz(:,:,:))
         Generating NVIDIA GPU code
       1188, !$acc loop gang ! blockidx%x
       1190, !$acc loop seq
       1192, !$acc loop vector(128) ! threadidx%x
       1215, !$acc loop vector(128) ! threadidx%x
       1221, !$acc loop seq
       1223, !$acc loop vector(128) ! threadidx%x
   1190, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1192, Loop is parallelizable
   1215, Loop is parallelizable
   1221, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1223, Loop is parallelizable
   1240, Generating present(fmz(:,:,:),wz(:,:,:),wfw(:,:),s(:,:,:),fmzf(:,:,:))
         Generating NVIDIA GPU code
       1242, !$acc loop gang ! blockidx%x
       1244, !$acc loop seq
       1246, !$acc loop vector(128) ! threadidx%x
       1269, !$acc loop vector(128) ! threadidx%x
       1275, !$acc loop seq
       1277, !$acc loop vector(128) ! threadidx%x
   1244, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1246, Loop is parallelizable
   1269, Loop is parallelizable
   1275, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1277, Loop is parallelizable
   1295, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1296, !$acc loop seq
       1297, !$acc loop vector(128) ! threadidx%x
   1296, Loop is parallelizable
   1297, Loop is parallelizable
   1304, Generating present(wz(:,:,:))
         Generating NVIDIA GPU code
       1305, !$acc loop seq
       1306, !$acc loop vector(128) ! threadidx%x
   1305, Loop is parallelizable
   1306, Loop is parallelizable
   1313, Generating update self(wz(:,:,:))
   1315, Generating update device(wz(:,:,:))
   1321, Generating present(pp(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),fmz(:,:,:),mx(:,:),p0(:,:,:))
         Generating NVIDIA GPU code
       1323, !$acc loop gang ! blockidx%x
       1325, !$acc loop seq
       1327, !$acc loop vector(128) ! threadidx%x
       1348, !$acc loop seq
       1350, !$acc loop vector(128) ! threadidx%x
   1325, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1327, Loop is parallelizable
   1348, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1350, Loop is parallelizable
   1372, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1373, !$acc loop seq
       1374, !$acc loop vector(128) ! threadidx%x
   1373, Loop is parallelizable
   1374, Loop is parallelizable
   1382, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1383, !$acc loop seq
       1384, !$acc loop vector(128) ! threadidx%x
   1383, Loop is parallelizable
   1384, Loop is parallelizable
   1395, Generating present(p0(:,:,:),fmz(:,:,:),zpbw(:,:),u(:,:,:),pp(:,:,:),mu(:,:))
         Generating NVIDIA GPU code
       1397, !$acc loop gang ! blockidx%x
       1399, !$acc loop vector(128) ! threadidx%x
       1401, !$acc loop seq
       1422, !$acc loop vector(128) ! threadidx%x
       1424, !$acc loop seq
   1399, Loop is parallelizable
   1422, Loop is parallelizable
   1448, Generating present(pp(:,:,:),p0(:,:,:),rmv(:,:),zpby(:,:),wz(:,:,:),v(:,:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1450, !$acc loop gang ! blockidx%x
       1452, !$acc loop seq
       1454, !$acc loop vector(128) ! threadidx%x
       1474, !$acc loop seq
       1476, !$acc loop vector(128) ! threadidx%x
   1448, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1452, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1454, Loop is parallelizable
   1474, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1476, Loop is parallelizable
   1497, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1499, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1500,   ! blockidx%x threadidx%x collapsed
   1508, Generating present(p0(:,:,:))
         Generating NVIDIA GPU code
       1510, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1511,   ! blockidx%x threadidx%x collapsed
   1518, Generating update self(p0(:,:,:))
   1520, Generating update device(p0(:,:,:))
   1524, Generating present(pp(:,:,:),p0(:,:,:),zpbw(:,:),u(:,:,:),rmu(:,:),mx2(:,:))
         Generating NVIDIA GPU code
       1526, !$acc loop gang ! blockidx%x
       1528, !$acc loop vector(128) ! threadidx%x
       1530, !$acc loop seq
       1551, !$acc loop vector(128) ! threadidx%x
       1553, !$acc loop seq
   1524, Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1528, Loop is parallelizable
   1551, Loop is parallelizable
wstagtox:
   1855, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1857, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1858,   ! blockidx%x threadidx%x collapsed
       1859,   ! blockidx%x threadidx%x collapsed
   1866, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1868, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1869,   ! blockidx%x threadidx%x collapsed
xtowstag:
   1883, Generating present(w(:,:,:),wx(:,:,:))
         Generating NVIDIA GPU code
       1885, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1886,   ! blockidx%x threadidx%x collapsed
       1887,   ! blockidx%x threadidx%x collapsed
   1894, Generating present(wx(:,:,:),w(:,:,:))
         Generating NVIDIA GPU code
       1896, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1897,   ! blockidx%x threadidx%x collapsed
xtoustag:
   1911, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1913, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1914,   ! blockidx%x threadidx%x collapsed
       1915,   ! blockidx%x threadidx%x collapsed
   1923, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1925, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1926,   ! blockidx%x threadidx%x collapsed
   1933, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1935, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1936,   ! blockidx%x threadidx%x collapsed
xtovstag:
   1950, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       1952, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1953,   ! blockidx%x threadidx%x collapsed
       1954,   ! blockidx%x threadidx%x collapsed
   1962, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       1964, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1965,   ! blockidx%x threadidx%x collapsed
   1972, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       1974, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1975,   ! blockidx%x threadidx%x collapsed
xtouvstag:
   1989, Generating update self(vx(:,:,:),ux(:,:,:))
   1992, Generating update device(vx(:,:,:),ux(:,:,:))
   1995, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       1997, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1998,   ! blockidx%x threadidx%x collapsed
       1999,   ! blockidx%x threadidx%x collapsed
   2007, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2009, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2010,   ! blockidx%x threadidx%x collapsed
   2017, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2019, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2020,   ! blockidx%x threadidx%x collapsed
   2028, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2030, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2031,   ! blockidx%x threadidx%x collapsed
       2032,   ! blockidx%x threadidx%x collapsed
   2040, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2042, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2043,   ! blockidx%x threadidx%x collapsed
   2050, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2052, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2053,   ! blockidx%x threadidx%x collapsed
uvstagtox:
   2067, Generating update self(v(:,:,:),u(:,:,:))
   2070, Generating update device(v(:,:,:),u(:,:,:))
   2073, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2075, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2076,   ! blockidx%x threadidx%x collapsed
       2077,   ! blockidx%x threadidx%x collapsed
   2085, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2087, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2088,   ! blockidx%x threadidx%x collapsed
   2095, Generating present(ux(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2097, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2098,   ! blockidx%x threadidx%x collapsed
   2106, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2108, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2109,   ! blockidx%x threadidx%x collapsed
       2110,   ! blockidx%x threadidx%x collapsed
   2118, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2120, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2121,   ! blockidx%x threadidx%x collapsed
   2128, Generating present(vx(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2130, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2131,   ! blockidx%x threadidx%x collapsed
divdamp:
   2147, Generating present(rmu(:,:),u(:,:,:),zdiv2(:,:,:))
         Generating NVIDIA GPU code
       2149, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2150,   ! blockidx%x threadidx%x collapsed
       2151,   ! blockidx%x threadidx%x collapsed
   2158, Generating present(zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2160, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2161,   ! blockidx%x threadidx%x collapsed
       2162,   ! blockidx%x threadidx%x collapsed
   2170, Generating present(rmu(:,:),zdiv2(:,:,:),u(:,:,:))
         Generating NVIDIA GPU code
       2172, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2173,   ! blockidx%x threadidx%x collapsed
       2174,   ! blockidx%x threadidx%x collapsed
   2181, Generating present(rmv(:,:),zdiv2(:,:,:),v(:,:,:))
         Generating NVIDIA GPU code
       2183, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2184,   ! blockidx%x threadidx%x collapsed
       2185,   ! blockidx%x threadidx%x collapsed
```

## 29/03/2022

```
pfesat:
    116, include 'pfwsat.inc'
           7, Generating implicit acc routine seq
              Generating acc routine seq
              Generating NVIDIA GPU code
pfwsat:
      2, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
allocate_moloch:
    144, Generating enter data create(ten0(:,:,:),qen0(:,:,:))
init_moloch:
    203, Generating enter data create(qc(:,:,:))
    208, Generating enter data create(qs(:,:,:),qr(:,:,:),qi(:,:,:))
    239, Generating enter data create(t(:,:,:),tvirt(:,:,:),tetav(:,:,:),qsat(:,:,:),pai(:,:,:),p(:,:,:),qv(:,:,:))
moloch:
    266, Generating update device(pai(:,:,:),t(:,:,:))
    268, Generating present(p(:,:,:),pai(:,:,:),t(:,:,:),qsat(:,:,:))
         Generating NVIDIA GPU code
        269, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        270,   ! blockidx%x threadidx%x collapsed
        271,   ! blockidx%x threadidx%x collapsed
    279, Generating update device(qc(:,:,:))
    281, Generating update device(qr(:,:,:),qi(:,:,:),qs(:,:,:),qv(:,:,:))
    282, Generating present(t(:,:,:),tvirt(:,:,:),qv(:,:,:),qs(:,:,:),qc(:,:,:),qi(:,:,:),qr(:,:,:))
         Generating NVIDIA GPU code
        283, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        284,   ! blockidx%x threadidx%x collapsed
        285,   ! blockidx%x threadidx%x collapsed
    304, Generating update device(qv(:,:,:))
    305, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:),qc(:,:,:))
         Generating NVIDIA GPU code
        306, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        307,   ! blockidx%x threadidx%x collapsed
        308,   ! blockidx%x threadidx%x collapsed
    315, Generating present(tvirt(:,:,:),t(:,:,:),qv(:,:,:))
         Generating NVIDIA GPU code
        316, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        317,   ! blockidx%x threadidx%x collapsed
        318,   ! blockidx%x threadidx%x collapsed
    330, Generating present(pai(:,:,:),tvirt(:,:,:),tetav(:,:,:))
         Generating NVIDIA GPU code
        331, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        332,   ! blockidx%x threadidx%x collapsed
        333,   ! blockidx%x threadidx%x collapsed
    339, Generating update self(qsat(:,:,:),qwitot(:,:,:),qwltot(:,:,:),tvirt(:,:,:),tetav(:,:,:),p(:,:,:))
    343, Generating present(ten0(:,:,:),qen0(:,:,:),t(:,:,:),qv(:,:,:))
         Generating implicit create(ten0$f(1:ten0$sd,1:ten0$sd,1:ten0$sd)) [if not already present]
    344, Loop is parallelizable
         Generating NVIDIA GPU code
        344,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    344, Generating present(ten0(:,:,:),t(:,:,:),qv(:,:,:),qen0(:,:,:))
         Generating implicit create(qen0$f(1:qen0$sd,1:qen0$sd,1:qen0$sd)) [if not already present]
    345, Loop is parallelizable
         Generating NVIDIA GPU code
        345,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    355, Generating present(pf(:,:,:),pai(:,:,:))
         Generating implicit create(pf$f(1:pf$sd49,1:pf$sd49,1:pf$sd49)) [if not already present]
    356, Loop is parallelizable
         Generating NVIDIA GPU code
        356,   ! blockidx%x threadidx%x auto-collapsed
             !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
    367, Generating update self(pf(:,:,:))
    368, Generating update self(tf(:,:,:))
filt3d:
    628, Generating NVIDIA GPU code
        629, !$acc loop gang ! blockidx%x
        631, !$acc loop vector(128) collapse(2) ! threadidx%x
        632,   ! threadidx%x collapsed
        639, !$acc loop vector(128) collapse(2) ! threadidx%x
        640,   ! threadidx%x collapsed
    628, Generating implicit copyout(p2d(jci1:jci2,ici1:ici2)) [if not already present]
         Generating implicit copyout(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(zdiv2(jci1-1:jci2+1,ici1-1:ici2+1,1:kz)) [if not already present]
    631, Loop is parallelizable
    632, Loop is parallelizable
    639, Loop is parallelizable
    640, Loop is parallelizable
filtpai:
    654, Generating NVIDIA GPU code
        655, !$acc loop gang ! blockidx%x
        657, !$acc loop vector(128) collapse(2) ! threadidx%x
        658,   ! threadidx%x collapsed
        665, !$acc loop vector(128) collapse(2) ! threadidx%x
        666,   ! threadidx%x collapsed
    654, Generating implicit copyout(p2d(jci1:jci2,ici1:ici2)) [if not already present]
         Generating implicit copyout(pai(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(pai(jci1-1:jci2+1,ici1-1:ici2+1,1:kz)) [if not already present]
    657, Loop is parallelizable
    658, Loop is parallelizable
    665, Loop is parallelizable
    666, Loop is parallelizable
filttheta:
    680, Generating NVIDIA GPU code
        681, !$acc loop gang ! blockidx%x
        683, !$acc loop vector(128) collapse(2) ! threadidx%x
        684,   ! threadidx%x collapsed
        691, !$acc loop vector(128) collapse(2) ! threadidx%x
        692,   ! threadidx%x collapsed
    680, Generating implicit copyout(p2d(jci1:jci2,ici1:ici2)) [if not already present]
         Generating implicit copyout(tetav(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(tetav(jci1-1:jci2+1,ici1-1:ici2+1,1:kz)) [if not already present]
    683, Loop is parallelizable
    684, Loop is parallelizable
    691, Loop is parallelizable
    692, Loop is parallelizable
sound:
    737, Generating NVIDIA GPU code
        738, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        739,   ! blockidx%x threadidx%x collapsed
    737, Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,kz)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
         Generating implicit copyin(u(jci1:jci2+1,ici1:ici2,kz),hx(jci1:jci2+1,ici1:ici2),hy(jci1:jci2,ici1:ici2+1)) [if not already present]
    746, Generating NVIDIA GPU code
        747, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        748,   ! blockidx%x threadidx%x collapsed
    746, Generating implicit copyin(w(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
         Generating implicit copyout(s(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
    756, Generating NVIDIA GPU code
        757, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        758,   ! blockidx%x threadidx%x collapsed
        759,   ! blockidx%x threadidx%x collapsed
    756, Generating implicit copyin(gzitak(2:kz)) [if not already present]
         Generating implicit copy(s(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
         Generating implicit copyin(hx(jci1:jci2+1,ici1:ici2),v(jci1:jci2,ici1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),hy(jci1:jci2,ici1:ici2+1)) [if not already present]
    774, Generating NVIDIA GPU code
        775, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        776,   ! blockidx%x threadidx%x collapsed
        777,   ! blockidx%x threadidx%x collapsed
    774, Generating implicit copyout(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,1:kz),fmz(jci1-1:jci2+1,ici1-1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),mx(jci1:jci2,ici1:ici2),rmv(jci1:jci2,ici1:ici2+1)) [if not already present]
    792, Generating NVIDIA GPU code
        793, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        794,   ! blockidx%x threadidx%x collapsed
        795,   ! blockidx%x threadidx%x collapsed
    792, Generating implicit copyout(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(v(jci1:jci2,ici1:ici2+1,1:kz),fmz(jci1-1:jci2+1,ici1-1:ici2+1,1:kz),u(jci1:jci2+1,ici1:ici2,1:kz),rmu(jci1:jci2+1,ici1:ici2),mx2(jci1:jci2,ici1:ici2),rmv(jci1:jci2,ici1:ici2+1)) [if not already present]
    813, Generating NVIDIA GPU code
        814, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        815,   ! blockidx%x threadidx%x collapsed
        816,   ! blockidx%x threadidx%x collapsed
    813, Generating implicit copyin(fmz(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(s(jci1:jci2,ici1:ici2,1:kz+1)) [if not already present]
    827, Generating NVIDIA GPU code
        828, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        829,   ! blockidx%x threadidx%x collapsed
    827, Generating implicit allocate(wwkw(jci1:jci2,ici1:ici2,k:k+1)) [if not already present]
         Generating implicit copyout(wwkw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(w(jci1:jci2,ici1:ici2,k:k+1)) [if not already present]
         Generating implicit copyin(ffilt(k)) [if not already present]
         Generating implicit copy(deltaw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(zdiv2(jci1:jci2,ici1:ici2,k-1:k),tetav(jci1:jci2,ici1:ici2,k-1:k),qv(jci1:jci2,ici1:ici2,k),fmzf(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyin(wwkw(jci1:jci2,ici1:ici2,k+1)) [if not already present]
         Generating implicit copyin(t(jci1:jci2,ici1:ici2,k-1),fmz(jci1:jci2,ici1:ici2,k-1:k),qsat(jci1:jci2,ici1:ici2,k-1:k),pai(jci1:jci2,ici1:ici2,k-1:k)) [if not already present]
    868, Generating NVIDIA GPU code
        869, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
        870,   ! blockidx%x threadidx%x collapsed
    868, Generating implicit copyin(w(jci1:jci2,ici1:ici2,k-1:k)) [if not already present]
         Generating implicit copyin(wwkw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copy(deltaw(jci1:jci2,ici1:ici2,k)) [if not already present]
         Generating implicit copyout(w(jci1:jci2,ici1:ici2,k)) [if not already present]
    879, Generating NVIDIA GPU code
        880, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        881,   ! blockidx%x threadidx%x collapsed
        882,   ! blockidx%x threadidx%x collapsed
    879, Generating implicit copy(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(w(jci1:jci2,ici1:ici2,1:kz+1),fmz(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
    916, Generating NVIDIA GPU code
        917, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        918,   ! blockidx%x threadidx%x collapsed
        919,   ! blockidx%x threadidx%x collapsed
    916, Generating implicit copyin(zdiv2(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(pai(jci1:jci2,ici1:ici2,1:kz)) [if not already present]
    931, Generating NVIDIA GPU code
        932, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        933,   ! blockidx%x threadidx%x collapsed
        934,   ! blockidx%x threadidx%x collapsed
    931, Generating implicit copyin(hx(jdi1:jdi2,ici1:ici2),coru(jdi1:jdi2,ici1:ici2),pai(jdi1-1:jdi2,ici1:ici2,1:kz),vd(jdi1-1:jdi2,ici1:ici2+1,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(tetav(jdi1-1:jdi2,ici1:ici2,1:kz),deltaw(jdi1-1:jdi2,ici1:ici2,1:kz+1),gzitakh(1:kz),mu(jdi1:jdi2,ici1:ici2)) [if not already present]
    951, Generating NVIDIA GPU code
        952, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        953,   ! blockidx%x threadidx%x collapsed
        954,   ! blockidx%x threadidx%x collapsed
    951, Generating implicit copyin(corv(jci1:jci2,idi1:idi2),pai(jci1:jci2,idi1-1:idi2,1:kz),tetav(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
         Generating implicit copyin(ud(jci1:jci2+1,idi1-1:idi2,1:kz),deltaw(jci1:jci2,idi1-1:idi2,1:kz+1),gzitakh(1:kz),hy(jci1:jci2,idi1:idi2)) [if not already present]
    972, Generating NVIDIA GPU code
        973, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        974,   ! blockidx%x threadidx%x collapsed
        975,   ! blockidx%x threadidx%x collapsed
    972, Generating implicit copyin(hx(jdi1:jdi2,ici1:ici2),coru(jdi1:jdi2,ici1:ici2),pai(jdi1-1:jdi2,ici1:ici2,1:kz),vd(jdi1-1:jdi2,ici1:ici2+1,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(tetav(jdi1-1:jdi2,ici1:ici2,1:kz),deltaw(jdi1-1:jdi2,ici1:ici2,1:kz+1),gzitakh(1:kz),mu(jdi1:jdi2,ici1:ici2)) [if not already present]
    991, Generating NVIDIA GPU code
        992, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
        993,   ! blockidx%x threadidx%x collapsed
        994,   ! blockidx%x threadidx%x collapsed
    991, Generating implicit copyin(hy(jci1:jci2,idi1:idi2),corv(jci1:jci2,idi1:idi2),pai(jci1:jci2,idi1-1:idi2,1:kz),tetav(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
         Generating implicit copyin(ud(jci1:jci2+1,idi1-1:idi2,1:kz),deltaw(jci1:jci2,idi1-1:idi2,1:kz+1),gzitakh(1:kz),mv(jci1:jci2,idi1:idi2)) [if not already present]
   1017, Generating NVIDIA GPU code
       1018, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1019,   ! blockidx%x threadidx%x collapsed
       1020,   ! blockidx%x threadidx%x collapsed
   1017, Generating implicit copyin(fmzf(jci1:jci2,ici1:ici2,2:kz),w(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
         Generating implicit copy(s(jci1:jci2,ici1:ici2,2:kz)) [if not already present]
   1026, Generating NVIDIA GPU code
       1027, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1028,   ! blockidx%x threadidx%x collapsed
   1026, Generating implicit copyout(s(jci1:jci2,ici1:ici2,1)) [if not already present]
   1033, Generating NVIDIA GPU code
       1034, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1035,   ! blockidx%x threadidx%x collapsed
   1033, Generating implicit copyout(s(jci1:jci2,ici1:ici2,kzp1)) [if not already present]
rdeno:
   1091, Generating implicit acc routine seq
         Generating acc routine seq
         Generating NVIDIA GPU code
wafone:
   1121, Generating NVIDIA GPU code
       1122, !$acc loop vector(128) ! threadidx%x
   1121, Generating implicit allocate(wfw(jci1:jci2,:)) [if not already present]
         Generating implicit copyout(wfw(jci1:jci2,1)) [if not already present]
   1122, Loop is parallelizable
   1128, Generating NVIDIA GPU code
       1129, !$acc loop gang ! blockidx%x
       1131, !$acc loop seq
       1133, !$acc loop vector(128) ! threadidx%x
       1156, !$acc loop vector(128) ! threadidx%x
       1162, !$acc loop seq
       1164, !$acc loop vector(128) ! threadidx%x
   1128, Generating implicit copy(pp(:,:,:)) [if not already present]
         Generating implicit copyin(fmzf(:,:,:),s(:,:,:),fmz(:,:,:)) [if not already present]
         Generating implicit copyout(wfw(:,:)) [if not already present]
         Generating implicit copy(wz(:,:,:)) [if not already present]
   1131, Complex loop carried dependence of s,pp prevents parallelization
         Loop carried dependence of pp prevents parallelization
         Loop carried backward dependence of pp prevents vectorization
         Loop carried reuse of pp prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1133, Loop is parallelizable
   1156, Loop is parallelizable
   1162, Complex loop carried dependence of fmz,fmzf,pp,s,wfw,wz prevents parallelization
   1164, Loop is parallelizable
   1181, Generating NVIDIA GPU code
       1182, !$acc loop gang ! blockidx%x
       1184, !$acc loop seq
       1186, !$acc loop vector(128) ! threadidx%x
       1209, !$acc loop vector(128) ! threadidx%x
       1215, !$acc loop seq
       1217, !$acc loop vector(128) ! threadidx%x
   1181, Generating implicit copyin(fmzf(:,:,:)) [if not already present]
         Generating implicit copy(wz(:,:,:),wfw(:,:)) [if not already present]
         Generating implicit copyin(s(:,:,:),fmz(:,:,:)) [if not already present]
   1184, Complex loop carried dependence of s,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of wfw prevents parallelization
   1186, Loop is parallelizable
   1209, Loop is parallelizable
   1215, Complex loop carried dependence of fmz,fmzf,s,wfw,wz prevents parallelization
   1217, Loop is parallelizable
   1235, Generating NVIDIA GPU code
       1236, !$acc loop seq
       1237, !$acc loop vector(128) ! threadidx%x
   1235, Generating implicit allocate(wz(jci1:jci2,:,1:kz)) [if not already present]
         Generating implicit copyin(wz(jci1:jci2,ici1,1:kz)) [if not already present]
         Generating implicit copyout(wz(jci1:jci2,ice1,1:kz)) [if not already present]
   1236, Loop is parallelizable
   1237, Loop is parallelizable
   1244, Generating NVIDIA GPU code
       1245, !$acc loop seq
       1246, !$acc loop vector(128) ! threadidx%x
   1244, Generating implicit allocate(wz(jci1:jci2,:,1:kz)) [if not already present]
         Generating implicit copyin(wz(jci1:jci2,ici2,1:kz)) [if not already present]
         Generating implicit copyout(wz(jci1:jci2,ice2,1:kz)) [if not already present]
   1245, Loop is parallelizable
   1246, Loop is parallelizable
   1259, Generating NVIDIA GPU code
       1260, !$acc loop gang ! blockidx%x
       1262, !$acc loop seq
       1264, !$acc loop vector(128) ! threadidx%x
       1285, !$acc loop seq
       1287, !$acc loop vector(128) ! threadidx%x
   1259, Generating implicit copyin(rmv(:,:),v(:,:,:)) [if not already present]
         Generating implicit copyout(zpby(:,:)) [if not already present]
         Generating implicit copy(wz(:,:,:)) [if not already present]
         Generating implicit copyin(mx(:,:)) [if not already present]
         Generating implicit copy(p0(:,:,:),pp(:,:,:)) [if not already present]
         Generating implicit copyin(fmz(:,:,:)) [if not already present]
   1262, Complex loop carried dependence of v,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1264, Loop is parallelizable
   1285, Complex loop carried dependence of mx,rmv,pp,fmz,v,zpby,wz,p0 prevents parallelization
   1287, Loop is parallelizable
   1309, Generating NVIDIA GPU code
       1310, !$acc loop seq
       1311, !$acc loop vector(128) ! threadidx%x
   1309, Generating implicit allocate(p0(:,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(p0(jci1,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyout(p0(jce1,ici1:ici2,1:kz)) [if not already present]
   1310, Loop is parallelizable
   1311, Loop is parallelizable
   1319, Generating NVIDIA GPU code
       1320, !$acc loop seq
       1321, !$acc loop vector(128) ! threadidx%x
   1319, Generating implicit allocate(p0(:,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(p0(jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyout(p0(jce2,ici1:ici2,1:kz)) [if not already present]
   1320, Loop is parallelizable
   1321, Loop is parallelizable
   1332, Generating NVIDIA GPU code
       1333, !$acc loop gang ! blockidx%x
       1335, !$acc loop vector(128) ! threadidx%x
       1337, !$acc loop seq
       1358, !$acc loop vector(128) ! threadidx%x
       1360, !$acc loop seq
   1332, Generating implicit copyin(fmz(:,:,:)) [if not already present]
         Generating implicit copy(pp(:,:,:)) [if not already present]
         Generating implicit copyin(mu(:,:)) [if not already present]
         Generating implicit copyout(zpbw(:,:)) [if not already present]
         Generating implicit copyin(u(:,:,:)) [if not already present]
         Generating implicit copy(p0(:,:,:)) [if not already present]
   1335, Loop is parallelizable
   1358, Loop is parallelizable
   1384, Generating NVIDIA GPU code
       1385, !$acc loop gang ! blockidx%x
       1387, !$acc loop seq
       1389, !$acc loop vector(128) ! threadidx%x
       1410, !$acc loop seq
       1412, !$acc loop vector(128) ! threadidx%x
   1384, Generating implicit copyin(rmv(:,:)) [if not already present]
         Generating implicit copy(pp(:,:,:)) [if not already present]
         Generating implicit copyin(v(:,:,:)) [if not already present]
         Generating implicit copyout(zpby(:,:)) [if not already present]
         Generating implicit copy(wz(:,:,:)) [if not already present]
         Generating implicit copyin(mx2(:,:),fmz(:,:,:)) [if not already present]
         Generating implicit copy(p0(:,:,:)) [if not already present]
   1387, Complex loop carried dependence of v,rmv,wz prevents parallelization
         Loop carried dependence of wz prevents parallelization
         Loop carried backward dependence of wz prevents vectorization
         Loop carried reuse of wz prevents parallelization
         Complex loop carried dependence of zpby prevents parallelization
   1389, Loop is parallelizable
   1410, Complex loop carried dependence of fmz,rmv,pp,v,zpby,wz,p0,mx2 prevents parallelization
   1412, Loop is parallelizable
   1433, Generating NVIDIA GPU code
       1434, !$acc loop seq
       1435, !$acc loop vector(128) ! threadidx%x
   1433, Generating implicit allocate(p0(:,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(p0(jci1,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyout(p0(jce1,ici1:ici2,1:kz)) [if not already present]
   1434, Loop is parallelizable
   1435, Loop is parallelizable
   1443, Generating NVIDIA GPU code
       1444, !$acc loop seq
       1445, !$acc loop vector(128) ! threadidx%x
   1443, Generating implicit allocate(p0(:,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyin(p0(jci2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copyout(p0(jce2,ici1:ici2,1:kz)) [if not already present]
   1444, Loop is parallelizable
   1445, Loop is parallelizable
   1456, Generating NVIDIA GPU code
       1457, !$acc loop gang ! blockidx%x
       1459, !$acc loop vector(128) ! threadidx%x
       1461, !$acc loop seq
       1482, !$acc loop vector(128) ! threadidx%x
       1484, !$acc loop seq
   1456, Generating implicit copyin(rmu(:,:)) [if not already present]
         Generating implicit copy(pp(:,:,:)) [if not already present]
         Generating implicit copyin(mx2(:,:)) [if not already present]
         Generating implicit copyout(zpbw(:,:)) [if not already present]
         Generating implicit copyin(u(:,:,:),fmz(:,:,:)) [if not already present]
         Generating implicit copy(p0(:,:,:)) [if not already present]
   1459, Loop is parallelizable
   1482, Loop is parallelizable
wstagtox:
   1786, Generating NVIDIA GPU code
       1787, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1788,   ! blockidx%x threadidx%x collapsed
       1789,   ! blockidx%x threadidx%x collapsed
   1786, Generating implicit copy(w(:,:,:),wx(:,:,:)) [if not already present]
   1796, Generating NVIDIA GPU code
       1797, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1798,   ! blockidx%x threadidx%x collapsed
   1796, Generating implicit copy(wx(:,:,:),w(:,:,:)) [if not already present]
xtowstag:
   1812, Generating NVIDIA GPU code
       1813, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1814,   ! blockidx%x threadidx%x collapsed
       1815,   ! blockidx%x threadidx%x collapsed
   1812, Generating implicit copy(w(:,:,:),wx(:,:,:)) [if not already present]
   1822, Generating NVIDIA GPU code
       1823, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1824,   ! blockidx%x threadidx%x collapsed
   1822, Generating implicit copy(wx(:,:,:),w(:,:,:)) [if not already present]
xtoustag:
   1838, Generating NVIDIA GPU code
       1839, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1840,   ! blockidx%x threadidx%x collapsed
       1841,   ! blockidx%x threadidx%x collapsed
   1838, Generating implicit copy(u(:,:,:),ux(:,:,:)) [if not already present]
   1849, Generating NVIDIA GPU code
       1850, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1851,   ! blockidx%x threadidx%x collapsed
   1849, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   1858, Generating NVIDIA GPU code
       1859, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1860,   ! blockidx%x threadidx%x collapsed
   1858, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
xtovstag:
   1874, Generating NVIDIA GPU code
       1875, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1876,   ! blockidx%x threadidx%x collapsed
       1877,   ! blockidx%x threadidx%x collapsed
   1874, Generating implicit copy(v(:,:,:),vx(:,:,:)) [if not already present]
   1885, Generating NVIDIA GPU code
       1886, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1887,   ! blockidx%x threadidx%x collapsed
   1885, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
   1894, Generating NVIDIA GPU code
       1895, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1896,   ! blockidx%x threadidx%x collapsed
   1894, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
xtouvstag:
   1915, Generating NVIDIA GPU code
       1916, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1917,   ! blockidx%x threadidx%x collapsed
       1918,   ! blockidx%x threadidx%x collapsed
   1915, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   1926, Generating NVIDIA GPU code
       1927, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1928,   ! blockidx%x threadidx%x collapsed
   1926, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   1935, Generating NVIDIA GPU code
       1936, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1937,   ! blockidx%x threadidx%x collapsed
   1935, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   1945, Generating NVIDIA GPU code
       1946, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1947,   ! blockidx%x threadidx%x collapsed
       1948,   ! blockidx%x threadidx%x collapsed
   1945, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
   1956, Generating NVIDIA GPU code
       1957, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1958,   ! blockidx%x threadidx%x collapsed
   1956, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
   1965, Generating NVIDIA GPU code
       1966, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1967,   ! blockidx%x threadidx%x collapsed
   1965, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
uvstagtox:
   1985, Generating NVIDIA GPU code
       1986, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       1987,   ! blockidx%x threadidx%x collapsed
       1988,   ! blockidx%x threadidx%x collapsed
   1985, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   1996, Generating NVIDIA GPU code
       1997, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       1998,   ! blockidx%x threadidx%x collapsed
   1996, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   2005, Generating NVIDIA GPU code
       2006, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2007,   ! blockidx%x threadidx%x collapsed
   2005, Generating implicit copy(ux(:,:,:),u(:,:,:)) [if not already present]
   2014, Generating NVIDIA GPU code
       2015, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2016,   ! blockidx%x threadidx%x collapsed
       2017,   ! blockidx%x threadidx%x collapsed
   2014, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
   2025, Generating NVIDIA GPU code
       2026, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2027,   ! blockidx%x threadidx%x collapsed
   2025, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
   2034, Generating NVIDIA GPU code
       2035, !$acc loop gang, vector(128) collapse(2) ! blockidx%x threadidx%x
       2036,   ! blockidx%x threadidx%x collapsed
   2034, Generating implicit copy(vx(:,:,:),v(:,:,:)) [if not already present]
divdamp:
   2052, Generating NVIDIA GPU code
       2053, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2054,   ! blockidx%x threadidx%x collapsed
       2055,   ! blockidx%x threadidx%x collapsed
   2052, Generating implicit copyin(rmu(jdi1:jdi2,ici1:ici2),zdiv2(jdi1-1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
   2062, Generating NVIDIA GPU code
       2063, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2064,   ! blockidx%x threadidx%x collapsed
       2065,   ! blockidx%x threadidx%x collapsed
   2062, Generating implicit copyin(zdiv2(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
   2073, Generating NVIDIA GPU code
       2074, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2075,   ! blockidx%x threadidx%x collapsed
       2076,   ! blockidx%x threadidx%x collapsed
   2073, Generating implicit copyin(rmu(jdi1:jdi2,ici1:ici2),zdiv2(jdi1-1:jdi2,ici1:ici2,1:kz)) [if not already present]
         Generating implicit copy(u(jdi1:jdi2,ici1:ici2,1:kz)) [if not already present]
   2083, Generating NVIDIA GPU code
       2084, !$acc loop gang, vector(128) collapse(3) ! blockidx%x threadidx%x
       2085,   ! blockidx%x threadidx%x collapsed
       2086,   ! blockidx%x threadidx%x collapsed
   2083, Generating implicit copyin(rmv(jci1:jci2,idi1:idi2),zdiv2(jci1:jci2,idi1-1:idi2,1:kz)) [if not already present]
         Generating implicit copy(v(jci1:jci2,idi1:idi2,1:kz)) [if not already present]
```
