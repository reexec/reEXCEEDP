# 디스크 이미지 확인 가이드 (Disc Image Check Guide)

이 문서는 사용자가 직접 정품 UMD로부터 덤프한 디스크 이미지(ISO)가 이 프로젝트의 기준 덤프와 1바이트 오차 없이 일치하는지 확인하는 절차를 설명합니다. 기준값은 프로젝트 생성 시 `psp_disc.py inspect --hash`로 측정한 값이며, redump 대조 결과는 `docs/analysis/disc-image.md`에 기록합니다(대응 항목이 있으면 redump 번호와 기준 해시를 함께 적습니다).

---

## 1. 기준값

| 항목 | 값 |
|---|---|
| 타이틀 | Pump It Up Exceed Portable |
| 시리얼 | ULKS-46042 (`PARAM.SFO` `DISC_ID` `ULKS46042`, PVD 볼륨 `(미측정)`) |
| 디스크 버전 | 1.02 |
| 총 크기 | 836,599,808 바이트 (408,496 섹터) |
| CRC-32 | `90b368f3` |
| MD5 | `4242f44dab25ec0e8f8c577049d53fe8` |
| SHA-1 | `90df0b8deebb8ce1fb513c15fc1f7e85b734b2eb` |

---

## 2. Windows에서 해시 검증 절차

```powershell
(Get-Item ".\<덤프>.iso").Length
Get-FileHash -Algorithm SHA1 ".\<덤프>.iso"
Get-FileHash -Algorithm MD5 ".\<덤프>.iso"
```

CRC-32는 7-Zip(`7z h -scrc* ".\<덤프>.iso"`) 또는 Python으로 확인합니다.

## 3. Linux / macOS에서 해시 검증 절차

```bash
stat -c %s "<덤프>.iso"
sha1sum "<덤프>.iso"
md5sum "<덤프>.iso"
```

## 4. 해시 불일치 시 주의사항

* **수정된 이미지/립(Rip) 버전**: 더미 파일이 제거되었거나 동영상이 재인코딩된 이미지(CSO 변환 후 역변환 등)는 기준 해시와 일치하지 않습니다.
* **업데이터 파티션 제거본**: `PSP_GAME/SYSDIR/UPDATE/`가 비어 있는 이미지는 실행에는 지장이 없을 수 있으나 ISO 전체 해시는 일치하지 않습니다.
* 실행 파일의 일치 여부는 `variants.json`의 SHA-1로 따로 확인됩니다(`register_disc.py`, 앱의 식별 단계).

---

# Disc Image Check Guide (English)

Procedure to verify a dumped UMD ISO against this project's reference dump. The reference values were measured with `psp_disc.py inspect --hash` when the project was created; the redump comparison is recorded in `docs/analysis/disc-image.md` (with the redump entry number and reference hashes when one exists).

## Reference Values

* Serial: ULKS-46042 (`DISC_ID` `ULKS46042`, volume `(미측정)`), disc version 1.02
* File size: 836,599,808 bytes (408,496 sectors)
* CRC-32: `90b368f3`
* MD5: `4242f44dab25ec0e8f8c577049d53fe8`
* SHA-1: `90df0b8deebb8ce1fb513c15fc1f7e85b734b2eb`

## Verification

On Windows (PowerShell):
```powershell
(Get-Item ".\<dump>.iso").Length
Get-FileHash -Algorithm SHA1 ".\<dump>.iso"
Get-FileHash -Algorithm MD5 ".\<dump>.iso"
```

On Linux:
```bash
sha1sum "<dump>.iso"
md5sum "<dump>.iso"
```
