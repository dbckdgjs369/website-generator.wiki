## 구조
페이지 및 컴포넌트 구조 ( `ElementStructure[]` )
```js
interface ElementStructure {
  id: string;
  type: keyof HTMLElementTagNameMap;
  inner?: ElementStructure[];
  style?: CSSStyleDeclaration | StringKeyStringValueObject;
  text?: string;
  events?: string;
  position?: Position;
  root?: boolean;
  props?: Record<string, string>;
}
```

페이지 리스트 구조

```js
atom<Record<string, ElementStructure[]>>
```