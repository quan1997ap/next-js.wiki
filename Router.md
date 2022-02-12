1. Cấu trúc
Next js chia router theo thư mục. 
--pages
    |--post
       |--[...otherPrams]   : trang động, nhận params tùy ý
       |--[id].tsx          : trang pages/post/1 ( params ) hoặc pages/post/1?name="first" ( query params )
       |--create.tsx        : trang pages/post/create
       |--index.tsx         : trang default khi và pages/post