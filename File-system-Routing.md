1. Cấu trúc
Next js chia router theo thư mục. 

```
--pages
    |--post
       |--[...lstIds]       : trang động, nhận params là 1 mảng
       |                      VD: pages/post/1/2/3     => {lstIds: [1,2,3]}
       |
       |--[id].tsx          : trang pages/post/1 ( params )
       |                      pages/post/1?name="first" ( query params )
       |
       |--create.tsx        : trang pages/post/create
       |--index.tsx         : trang default khi và pages/post
```
2. Show params
```
import { useRouter } from 'next/router';
import * as React from 'react';

export interface DetailPageProps {
}

export default function DetailPage (props: DetailPageProps) {

  const route = useRouter();

  console.log(route.query)
  return (
    <div>
      {JSON.stringify(route.query)}
    </div>
  );
}

```

3. Thứ tự ưu tiên
```
VD:
có 3 trang 
  post/create.tsx
  post/[id].tsx
=>
post/create => post/create.tsx    : Chính xác
post/1      => post/[id].tsx      : Match router
```