# mod_moloch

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
