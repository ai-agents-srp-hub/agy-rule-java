# Java 전용: Javadoc 작성 규칙 (Java Javadoc Specification Rule)

## 1. 개요 및 목적 (Context & Purpose)
Java 소스 코드(`.java`) 내 모든 메서드의 기능 명세를 표준화하고 일관된 Javadoc 문서를 유지하기 위함입니다. JDK 25 이상 및 JSpecify 널 안정성(`@NullMarked`) 환경을 전제로 하며, 엄격한 구조 순서와 포맷 제어를 통해 가독성과 문서 정합성을 보장합니다.

## 2. 환경 및 사전조건 (Prerequisites)
- **대상 범위**: 모든 메서드(생성자 포함, `public`/`protected`/`default`/`private` 무관)에 대해 Javadoc을 필수로 작성하십시오.
- **표준 지원 스펙**: JDK 25 이상 및 JSpecify 사양 준수.
- **NullMarked 전제**: 파일이 속한 패키지에 `@org.jspecify.annotations.NullMarked`가 적용되어 있음을 전제로 작성하십시오. (별도 널 가능성이 있는 파라미터나 반환값에만 Javadoc 설명 보강)

## 3. 작성 및 번역 규칙 (Authoring & Translation Rules)
1. **한글 변환 원칙**:
   - 기존 또는 신규 작성 시 영문 설명문은 자연스러운 한글로 변환하여 작성하십시오.
   - 단, 코드 내 식별자인 **변수명, 클래스명, 메서드명, 상수명 등은 원문(영어)을 그대로 유지**하십시오.
2. **`@throws` 태그 필수 동기화**:
   - 메서드 시그니처에 `throws XXXException`이 선언되어 있다면 Javadoc에 해당 예외에 대한 `@throws` 태그와 발생 원인 설명을 반드시 누락 없이 추가하십시오.
3. **개정이력(Revision History) 표준 템플릿**:
   - 메서드에 기존 개정이력이 없는 경우, 아래의 `<pre>` 블록 템플릿을 사용하여 작성하십시오:
     ```html
     * <pre>
     * [개정이력]
     * 날짜 | 작성자 | 내용
     * ------------------------------------------------------------------------------------------------
     * <작성일자>. parkjunhong77@gmail.com 최초 작성
     * </pre>
     ```
   - `<작성일자>` 선택 우선순위:
     1. 해당 메서드의 기존 Javadoc `@since`
     2. 선언된 클래스(파일 레벨) Javadoc의 `@since`
     3. 위 정보가 모두 없는 경우 날짜 라인을 생략하거나 당일 작성일자를 기록하지 않음
4. **`@version` 현행화**:
   - 메서드의 구현 로직이나 내부 알고리즘이 변경된 경우 `@version` 정보를 최신 상태로 갱신하십시오.
5. **기존 내용 보존 우선 (Preservation)**:
   - 메서드 구현 내용이 변경되거나 파라미터가 변경되지 않는 한, 임의로 문장을 재작성하지 말고 기존 Javadoc 내용을 우선적으로 유지하십시오.

## 4. 문서 구조 및 포맷 제어 (Formatting & Structure Constraints)

### 4.1 태그 및 섹션 구조 순서 (엄격 준수)
Javadoc 내부 구성 요소는 반드시 아래의 순서를 지켜야 합니다:
> **메서드 설명** &rarr; `<빈 줄>` &rarr; **개정이력 (`<pre>`)** &rarr; `<빈 줄>` &rarr; **`@param` 영역** &rarr; `<빈 줄>` &rarr; **`@return`** &rarr; `<빈 줄>` &rarr; **`@throws` 영역** &rarr; `<빈 줄>` &rarr; **`@since` 및 `@version` (기존 존재 시)** &rarr; `<빈 줄>` &rarr; **`@see` 영역**

### 4.2 공백 및 빈 줄 제어 규칙
1. **섹션 간 공백 (1개 고정)**:
   - 서로 다른 섹션(예: 설명과 개정이력 사이, 개정이력과 `@param` 사이, `@return`과 `@throws` 사이 등) 사이의 빈 줄(`*`)은 **오직 1개만 허용**합니다.
   - 연속된 2개 이상의 빈 줄(`*` 라인)은 반드시 1개로 병합하십시오.
2. **동일 태그 간 공백 금지 (Strictly No Empty Line)**:
   - 동일한 태그가 연속되는 영역(`@param` 사이, `@throws` 사이, `@see` 사이)에는 **빈 줄을 절대 허용하지 않습니다**.
3. **마지막 줄 공백 금지**:
   - Javadoc 닫는 태그(`*/`) 바로 윗줄에는 빈 줄(`*`)을 남기지 마십시오. 반드시 내용이 작성된 라인 바로 다음 줄에 `*/`로 닫아야 합니다.

## 5. 코드 패턴 및 사례 (Good vs Bad Examples)

- 날짜포맷은 "yyyy. mm. dd" 
- 작성자 정보는 개발자의 email 정보.

### 올바른 패턴 (Good)
```java
/**
 * 지정된 사용자 식별자를 기반으로 회원 상세 정보를 조회합니다.
 *
 * <pre>
 * [개정이력]
 * 날짜            | 작성자                    | 내용
 * ------------------------------------------------------------------------------------------------
 * 2026. 03. 15.    parkjunhong77@gmail.com     최초 작성
 * </pre>
 *
 * @param userId 조회 대상 사용자의 고유 식별자 (null 불가)
 * @param includeDeleted 삭제된 회원 정보 포함 여부
 *
 * @return 조회된 회원 상세 정보 DTO
 *
 * @throws UserNotFoundException 일치하는 사용자가 존재하지 않는 경우
 * @throws DatabaseAccessException 데이터베이스 연동 실패 시
 *
 * @since 1.0.0
 * @version 1.0.2
 *
 * @see com.example.app.user.dto.UserResponseDto
 */
public UserResponseDto getUserDetails(String userId, boolean includeDeleted) 
        throws UserNotFoundException, DatabaseAccessException {
    // 구현 로직
}
```

### 지양해야 할 패턴 (Bad)
```java
/**
 * Retrieve user details by user ID. // 위반 1: 영문 설명을 한글로 변환하지 않음
 *
 * @param userId User identifier // 위반 2: 개정이력(<pre>) 블록 누락
 *                                // 위반 3: 동일 @param 태그 사이에 불필요한 빈 줄 존재
 * @param includeDeleted Flag
 * @return User DTO
 *                                // 위반 4: throws 선언이 있음에도 @throws 태그 누락
 *
 *                                // 위반 5: 2개 이상의 연속된 빈 줄 발생
 * */                             // 위반 6: 닫는 태그 바로 윗줄에 빈 줄 존재
public UserResponseDto getUserDetails(String userId, boolean includeDeleted) 
        throws UserNotFoundException {
    // 구현 로직
}
```

## 6. 예외 및 주의사항 (Exceptions & Edge Cases)
- **오버라이드 메서드 (`@Override`)**: 부모 인터페이스나 클래스에 이미 표준 Javadoc이 충실하게 작성되어 있는 경우 `{@inheritDoc}`을 사용할 수 있으나, 추가적인 예외 선언이나 메서드 동작 변경이 있다면 위 규칙에 따라 개정이력과 세부 태그를 명시하십시오.
- **인라인 HTML 태그**: 개정이력 `<pre>` 블록 내부의 서식 표기 시 줄바꿈 및 간격을 유지하고, 문서가 HTML 파서에 의해 왜곡되지 않도록 주의하십시오.
