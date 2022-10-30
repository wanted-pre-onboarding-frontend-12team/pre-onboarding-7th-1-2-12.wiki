## TypeScript 오류 모음😅

```
IntrinsicAttributes 형식에 할당 할 수 없습니다.
```
 원인 : Props에 Type을 지정하지 않음.  
 해결 : props에 Type 지정.

```
// Styled-components의 CSS Type
import styled, { CSSProperties } from 'styled-components';

props: CSSProperties
```

