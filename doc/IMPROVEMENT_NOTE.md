# 개선 사항 제안

## 개선 대상

`src/features/nodes/email-confirm-send/ConfirmSendConfig.tsx`

## 현재 문제점

현재 `ConfirmSendConfig` 컴포넌트는 발송 확인 노드의 여러 책임을 한 번에 처리하고 있습니다.

주요 역할은 다음과 같습니다.

- FlowStore에서 각 노드 데이터 조회
- Gmail 연동 여부 조회
- 발송 전 자동 검증 항목 구성
- 수신자, 제목, 미리보기 텍스트 요약 표시
- 이메일 미리보기 렌더링
- PC / 모바일 미리보기 전환
- 발송 확인 Dialog 제어
- 실제 발송 API 호출
- 발송 실패 에러 표시
- 발송 성공 화면 렌더링

하나의 컴포넌트가 데이터 조회, 검증 로직, 미리보기 UI, 발송 요청, Dialog 상태, 성공/실패 상태까지 모두 담당하고 있어 코드 흐름을 추적하기 어렵습니다.

특히 발송 성공 상태는 `sent` local state에 의존하고 있습니다. 발송 성공 시 `setSent(true)`를 호출하고, `sent`가 true이면 `ConfirmSendConfig` 내부 화면을 발송 완료 화면으로 교체하는 구조입니다.

```tsx
const [sent, setSent] = useState(false)

if (sent) {
  return (
    <div>
      <h2>발송이 완료됐어요!</h2>
      <Button variant="outline" onClick={() => closeConfig()}>
        캠페인으로 돌아가기
      </Button>
    </div>
  )
}
```

이 방식은 구현은 단순하지만, 발송 완료 안내가 현재 컴포넌트의 생명주기에 강하게 묶입니다. 만약 상위 설정 화면이 닫히거나 ConfirmSendConfig가 언마운트되면 sent 상태도 함께 사라져, 실제 메일이 발송되었더라도 사용자가 완료 안내를 확인하지 못할 수 있습니다.

실제 테스트 중에도 발송 확인 Dialog에서 발송 버튼을 클릭했을 때, 로컬 메일 캡처 도구에는 메일이 도착했지만 설정 화면이 먼저 닫히는 듯한 흐름을 확인했습니다. 정확한 원인은 상위 설정 모달의 닫힘 로직까지 함께 봐야 하지만, 현재처럼 발송 상태와 Dialog 상태, 완료 UI가 한 컴포넌트에 섞여 있으면 이런 UI 흐름을 추적하고 수정하기 어렵습니다.

개선 방향

1. ConfirmSendConfig의 책임을 다음과 같이 분리하고 싶습니다.

```
ConfirmSendConfig
 ├─ SendInfoSummary
 ├─ SendValidationList
 ├─ EmailPreviewPanel
 ├─ SendConfirmDialog
 └─ SendSuccessDialog 또는 상위 Toast
```

예시) 이메일 미리보기 분리

이메일 미리보기 영역은 별도 컴포넌트로 분리할 수 있습니다.

```
<EmailPreviewPanel
  blocks={emailBlocks}
  brandColor={emailBrandColor}
  fromName={emailData?.fromName}
  subject={subject}
  previewText={previewText}
  previewMode={previewMode}
  onChangePreviewMode={setPreviewMode}
/>
```

이렇게 분리하면 ConfirmSendConfig는 미리보기 내부 레이아웃보다, 어떤 데이터를 넘길지만 관리하게 됩니다.

1. 발송 요청 로직 분리

현재 발송 요청은 `handleSend` 내부에서 `sending`, `sendError`, `sent` 상태를 직접 제어하고 있습니다. 하지만 이메일 발송은 서버 상태를 변경하는 비동기 작업이므로 TanStack Query의 `useMutation`으로 분리하면 `isPending`, `error`, `isSuccess` 같은 상태를 표준화해서 사용할 수 있습니다.

예를 들어 다음과 같이 발송 요청을 별도 hook으로 분리할 수 있습니다.

```tsx
const {
  mutate: sendEmail,
  isPending,
  error,
  isSuccess,
} = useMutation({
  mutationFn: async () => {
    const { nodes } = buildDefinition()

    const res = await fetch('/api/email/send', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ nodes }),
    })

    const data = await res.json().catch(() => ({}))

    if (!res.ok) {
      throw new Error(data.error ?? '발송에 실패했습니다.')
    }

    return data
  },
})

```

## 기대 효과

컴포넌트의 책임이 분리되어 코드 흐름을 더 쉽게 이해할 수 있습니다. 발송 정보 요약, 자동 검증, 이메일 미리보기, 발송 확인 Dialog, 발송 완료 안내를 각각 독립적으로 관리할 수 있어 유지보수성이 좋아집니다.

또한 발송 요청 로직을 `useMutation` 기반 hook으로 분리하면 로딩, 성공, 실패 상태를 표준화해서 다룰 수 있습니다. 이를 통해 `sending`, `sendError`, `sent` 같은 local state를 컴포넌트 내부에서 직접 관리하는 부담을 줄일 수 있습니다.
