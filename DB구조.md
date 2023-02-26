# Firebase DB 구조

## 전체 Collection
```ts
members
store
reviews
store
store-smaple // main page 요청을 위해 따로 분리
```

## 하위 문서

- `Doc` Store
```ts
type Store = {
    name: string;
    phone: string;
    coordinates: [number, number];
    images: string[];
    nid: string;
    description: string;
    address: string;
    foodKind: string;
}
```