# mod_moloch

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
