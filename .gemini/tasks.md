# 소셜 미디어 대시보드 UI 구현 계획 (v4)

이 문서는 Dribbble 디자인을 기반으로 대시보드 UI를 구현하기 위한 실행 계획입니다. Gemini 에이전트가 각 단계를 주도하여 코드를 생성하고 파일을 수정합니다. 사용자는 각 단계의 결과를 검증하고 다음 단계 진행을 승인합니다.

---

### **✅ 개발 워크플로우**

1.  **단계 제안**: Gemini가 현재 단계의 목표와 실행할 코드 변경사항을 제안합니다.
2.  **코드 실행**: Gemini가 `write_file`, `run_shell_command` 등의 도구를 사용하여 제안된 내용을 실행합니다.
3.  **사용자 검증**: 사용자는 `pnpm run dev`로 로컬 서버를 실행하여 변경사항을 시각적으로 확인하고 오류 여부를 검토합니다.
4.  **승인 및 커밋**: 결과가 만족스러우면 다음 단계 진행을 승인하고, 제안된 Git 메시지로 변경사항을 커밋합니다.

---

### **Phase 1: 환경 설정 및 디자인 시스템 기반 구축**

*본격적인 개발에 앞서, 디자인 시스템을 코드로 옮기고 필요한 라이브러리를 설치합니다.*

- [x] **Task 1.1: Tailwind CSS 설정 파일 업데이트**
    - **목표**: `design.json`의 테마(색상, 폰트 크기, 간격 등)를 `tailwind.config.ts`에 반영하여 일관된 스타일의 유틸리티 클래스를 사용하도록 설정합니다.
    - **실행**: Gemini가 `tailwind.config.ts` 파일을 생성된 코드로 덮어씁니다.
    - **Git Commit**: `feat(theme): tailwind.config.ts에 디자인 시스템 적용`

- [ ] **Task 1.2: 전역 CSS 및 폰트 설정**
    - **목표**: `app/globals.css`에 `Inter` 폰트를 적용하고, `design.json`의 배경색 등 기본 스타일을 설정합니다.
    - **실행**: Gemini가 `app/globals.css`와 `app/layout.tsx` 파일을 수정합니다.
    - **Git Commit**: `feat(theme): 전역 CSS 설정 및 Inter Tont 적용`

- [ ] **Task 1.3: UI 라이브러리 설치 및 초기화**
    - **목표**: 대시보드 구현에 필요한 `shadcn/ui`, 차트 라이브러리(`recharts`), 아이콘 라이브러리(`lucide-react`)를 설치하고 `shadcn/ui`를 초기화합니다.
    - **실행**: Gemini가 `pnpm`과 `npx`를 사용하여 필요한 라이브러리를 설치하고 설정 파일을 수정합니다.
    - **Git Commit**: `build(deps): shadcn/ui, recharts, lucide-react 설치 및 초기화`

---

### **Phase 2: 기본(Atomic) 컴포넌트 구현**

*재사용 가능한 가장 작은 단위의 컴포넌트를 구현합니다.*

- [ ] **Task 2.1: `shadcn/ui` Button 컴포넌트 추가 및 스타일링**
    - **목표**: `shadcn/ui`의 `Button` 컴포넌트를 프로젝트에 추가하고, `design.json`의 `primary`, `secondary` 스타일에 맞게 수정합니다.
    - **실행**: Gemini가 `npx shadcn-ui@latest add button`을 실행하고, 생성된 `components/ui/button.tsx` 파일을 수정합니다.
    - **Git Commit**: `feat(ui): Button 컴포넌트 추가 및 커스텀 스타일 적용`

- [ ] **Task 2.2: `shadcn/ui` Card 컴포넌트 추가 및 스타일링**
    - **목표**: 위젯의 기반이 될 `Card` 컴포넌트를 추가하고, `design.json`에 맞게 `padding`, `border` 등의 스타일을 조정합니다.
    - **실행**: Gemini가 `npx shadcn-ui@latest add card`를 실행하고, 생성된 `components/ui/card.tsx` 파일을 수정합니다.
    - **Git Commit**: `feat(ui): Card 컴포넌트 추가 및 커스텀 스타일 적용`

---

### **Phase 3: 복합(Composite) 컴포넌트 및 레이아웃 구현**

*기본 컴포넌트를 조합하여 앱의 전체 구조를 만듭니다.*

- [ ] **Task 3.1: `Sidebar` 컴포넌트 구현**
    - **목표**: `lucide-react` 아이콘과 `Button` 컴포넌트를 사용하여 `Sidebar`를 구현합니다.
    - **실행**: Gemini가 `components/layout/Sidebar.tsx` 파일을 생성하고 코드를 작성합니다.
    - **Git Commit**: `feat(layout): Sidebar 컴포넌트 구현`

- [ ] **Task 3.2: `Header` 컴포넌트 구현**
    - **목표**: `shadcn/ui`의 `Input`, `Avatar` 컴포넌트를 추가/조합하여 `Header`를 구현합니다.
    - **실행**: Gemini가 필요한 `shadcn/ui` 컴포넌트를 추가하고, `components/layout/Header.tsx` 파일을 생성하여 코드를 작성합니다.
    - **Git Commit**: `feat(layout): Header 컴포넌트 구현`

- [ ] **Task 3.3: 메인 앱 레이아웃 조립**
    - **목표**: `app/layout.tsx`에서 `Sidebar`와 `Header`를 배치하여 전체 앱의 최종 레이아웃을 완성합니다.
    - **실행**: Gemini가 `app/layout.tsx` 파일을 수정하여 레이아웃을 조립합니다.
    - **Git Commit**: `feat(layout): Sidebar와 Header를 포함한 전체 앱 레이아웃 조립`

---

### **Phase 4: 대시보드 위젯 구현**

*`Card` 컴포넌트 위에 데이터를 시각화하는 위젯들을 구현합니다.*

- [ ] **Task 4.1: `StatCard` 위젯 구현**
    - **목표**: 주요 통계 수치를 보여주는 `StatCard` 위젯을 구현합니다.
    - **실행**: Gemini가 `components/widgets/StatCard.tsx` 파일을 생성하고, `Card` 컴포넌트 기반으로 코드를 작성합니다.
    - **Git Commit**: `feat(widgets): 주요 통계 표시를 위한 StatCard 위젯 구현`

- [ ] **Task 4.2: `AnalyticsChart` 위젯 구현**
    - **목표**: `recharts`를 사용하여 시계열 데이터를 보여주는 라인 차트 위젯을 구현합니다.
    - **실행**: Gemini가 `components/widgets/AnalyticsChart.tsx` 파일을 생성하고, `recharts`와 `Card`를 사용하여 코드를 작성합니다.
    - **Git Commit**: `feat(widgets): recharts 기반의 AnalyticsChart 위젯 구현`

---

### **Phase 5: 최종 페이지 조립 및 완성**

- [ ] **Task 5.1: 대시보드 페이지에 위젯 배치**
    - **목표**: 구현된 모든 위젯을 `app/page.tsx`의 반응형 그리드 레이아웃 위에 배치합니다.
    - **실행**: Gemini가 `app/page.tsx` 파일을 수정하여 위젯들을 조립합니다.
    - **Git Commit**: `feat(pages): 대시보드 메인 페이지에 위젯 조립 및 배치`