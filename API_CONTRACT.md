# API Spec Pengajuan Pinjaman
Fitur: **pengajuan pinjaman** (Loan service). Identitas user diambil dari token JWT, bukan dari body. Proses pengajuan berjalan secara asynchronous.

## Endpoint

| Method | Path | Fungsi |
|---|---|---|
| `POST` | `/v1/loan-applications` | Membuat pengajuan |
| `GET` | `/v1/loan-applications` | Daftar pengajuan milik user |
| `GET` | `/v1/loan-applications/{applicationId}` | Detail dan status |
| `POST` | `/v1/loan-applications/{applicationId}/cancel` | Membatalkan pengajuan |

**Header untuk semua endpoint**: `Authorization: Bearer <JWT>`

## 1. Membuat pengajuan

Endpoint: `/v1/loan-applications`

Method: `POST`

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `requestedAmount` | integer | ya | Jumlah pinjaman (Rupiah) |
| `tenorMonths` | integer | ya | Tenor: 3, 6, 12, atau 24 |
| `purpose` | string | ya | Tujuan pinjaman |
| `monthlyIncome` | integer | ya | Penghasilan bulanan (Rupiah) |
| `consentToCreditCheck` | boolean | ya | Harus `true`, persetujuan pengecekan kredit |

```json
{
  "requestedAmount": 5000000,
  "tenorMonths": 6,
  "purpose": "WORKING_CAPITAL",
  "monthlyIncome": 8000000,
  "consentToCreditCheck": true
}
```

**Response sukses: `202 Accepted`**

```json
{
  "data": {
    "applicationId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "status": "SUBMITTED",
    "requestedAmount": 5000000,
    "tenorMonths": 6,
    "purpose": "WORKING_CAPITAL",
    "decision": null,
    "submittedAt": "2026-12-04T03:15:00Z",
    "updatedAt": "2026-12-04T03:15:00Z"
  },
  "success": true
}
```

## 2. Detail pengajuan

Endpoint: `/v1/loan-applications/{applicationId}`

Method: `GET`

**Request body:** None.

**Response sukses: `200 OK`**

```json
{
  "data": {
    "applicationId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "status": "APPROVED",
    "requestedAmount": 5000000,
    "tenorMonths": 6,
    "purpose": "WORKING_CAPITAL",
    "decision": {
        "approvedAmount": 5000000,
        "monthlyInstallment": 925000,
        "rejectionReasonCode": null
    },
    "submittedAt": "2026-12-04T03:15:00Z",
    "updatedAt": "2026-12-04T03:42:10Z",
    },
  "success": true
}
```

`decision` hanya terisi saat status `APPROVED` atau `REJECTED`. Jika ditolak, `rejectionReasonCode` berisi alasannya (contoh: `CREDIT_SCORE_TOO_LOW`).

## 3. Daftar pengajuan

Endpoint: `/v1/loan-applications?status=APPROVED&page=1&size=20`

Method: `GET`

**Query param (opsional):** `status`, `page` (default 1), `size` (default 20, maks 50).

**Response sukses: `200 OK`**

```json
{
  "data": {
    "items": [
      {
        "applicationId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "status": "APPROVED",
        "requestedAmount": 5000000,
        "tenorMonths": 6,
        "purpose": "WORKING_CAPITAL",
        "decision": { "approvedAmount": 5000000, "monthlyInstallment": 925000, "rejectionReasonCode":     null },
        "submittedAt": "2026-12-04T03:15:00Z",
        "updatedAt": "2026-12-04T03:42:10Z"
      }
    ],
  },
  "pagination": {
    "page": 1,
    "size": 20,
    "totalItems": 1,
    "totalPage": 10,
  },
  "success": true
}
```

## 4. Membatalkan pengajuan

Endpoint: `/v1/loan-applications/{applicationId}/cancel`

Method: `POST`

**Request body:** None; Hanya untuk pengajuan dengan status `SUBMITTED` atau `UNDER_REVIEW`.

**Response sukses: `200 OK`**: dengan `"status": "CANCELLED"`.

```json
{
  "success": true,
  "data": {
      "applicationId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "status": "APPROVED",
      "requestedAmount": 5000000,
      "tenorMonths": 6,
      "purpose": "WORKING_CAPITAL",
      "decision": {
        "approvedAmount": 5000000,
        "monthlyInstallment": 925000,
        "rejectionReasonCode": null
      },
      "submittedAt": "2026-12-04T03:15:00Z",
      "updatedAt": "2026-12-04T03:42:10Z"
  }
}
```

## Flow Status pengajuan

`SUBMITTED` → `UNDER_REVIEW` → `APPROVED` atau `REJECTED`. Dari `SUBMITTED` atau `UNDER_REVIEW`, pengajuan juga bisa menjadi `CANCELLED`.

## Format error (semua endpoint)

```json
{
  "success": false,
  "exception": {
    "code": "KYC_NOT_VERIFIED",
    "message": "Verifikasi identitas (e-KYC) belum selesai",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
  }
}
```

Format Error untuk status 5xx:

```json
{
  "success": false,
  "exception": {
    "code": "INTERNAL_ERROR",
    "message": "Internal System Error, please contact Support Admin.",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
  }
}
```

`code` adalah kode bisnis yang stabil untuk dipakai aplikasi mobile. `traceId` dipakai tim operasi untuk menelusuri log dan trace.

| HTTP | `code` | Penyebab |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Field tidak valid (cek `details`) |
| 401 | `UNAUTHORIZED` | Token tidak ada atau tidak valid |
| 404 | `APPLICATION_NOT_FOUND` | Pengajuan tidak ada atau bukan milik user |
| 409 | `ACTIVE_LOAN_EXISTS` | Masih ada pengajuan atau pinjaman aktif |
| 409 | `INVALID_STATE` | Status tidak mengizinkan aksi (misalnya membatalkan yang sudah `APPROVED`) |
| 422 | `KYC_NOT_VERIFIED` | e-KYC belum selesai |
| 422 | `IDEMPOTENCY_KEY_REUSED` | Key sama dengan body berbeda |
| 429 | `RATE_LIMITED` | Terlalu banyak request |
| 500 | `INTERNAL_ERROR` | Ada kode yang rusak dan tidak berjalan semestinya |