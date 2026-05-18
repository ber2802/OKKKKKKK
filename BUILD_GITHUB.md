# Build tren GitHub cho roothide Dopamine 2

## Cach dung

1. Tao repo GitHub moi.
2. Upload tat ca file trong thu muc nay len repo.
3. Vao tab `Actions`.
4. Chon workflow `Build VCAM4iOS roothide`.
5. Bam `Run workflow`.
6. Tai artifact `VCAM4iOS-roothide-deb`.
7. Giai nen artifact de lay file `.deb`, sau do cai bang Sileo/Zebra trong roothide.

## Ghi chu ky thuat

- Workflow dung `roothide/theos` va build voi `THEOS_PACKAGE_SCHEME=roothide`.
- Workflow tai truc tiep `iPhoneOS16.5.sdk.tar.xz` de tranh loi `api.github.com request failed` cua script `install-sdk latest`.
- Package metadata dung `Architecture: iphoneos-arm64e`, phu hop roothide.
- Target build la iOS 15.0 tro len vi Dopamine 2/roothide nam o nhom iOS 15+.
- Code hook va chuc nang goc trong `Tweak.x` duoc giu nguyen; chi bo sung import/framework/build flags de compile voi SDK moi.
- Phan chon video chi duoc sua kieu du lieu `NSURL` -> file path de tranh loi runtime tren iOS moi, khong doi workflow su dung.
