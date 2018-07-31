# Các hàm sử dụng với các bài Post

### Hiển thị title : the_title()
- parameter :  

### Kiểm tra tồn tại ảnh : has_post_thumbnail()
- parameter :

### Hiển thị ảnh : the_post_thumbnail()
- parameter :
  + '(size ảnh)' : Hiện thị ảnh theo kích thước bao nhiêu
  + 'thumbnail' : Hiện thị theo kích thước được setup trong site admin là Thumbnail size
  + 'medium' : Hiện thị theo kích thước được setup trong site admin là Medium size
  + 'large' : Hiện thị theo kích thước được setup trong site admin là Large size

### Hiển thị nội dung : the_content()
- parameter : 

### Hiển thị tóm tắt nội dung : the_excerpt()
- parameter : 

### Hiển thị value trong thẻ thuộc tính title : the_title_attribute()
- parameter :

### Hiển thị id post : get_the_ID()
- parameter : 

### Hiển thị đường dẫn đến post : the_permalink()
- parameter :  
  + get_the_ID() : hiển thị đường dẫn tới id post nào đó

### Hiển thị người tạo post : get_the_author()
- parameter : 

### Hiển thị ngày tạo : get_the_date()
- parameter  

### Hiển thị list category của bài viết : get_the_category_list()
- parameter : 
  + '(kí tự bất gì)' : kí tự ngăn cách giữa các category

### Kiểm tra tồn tại tag : has_tag()
- parameter :

### Hiển thị tag của post : get_the_tag_list()
- parameter :
  + '(kí tự bất kì)' : kí tự ngăn cách giữa các tag

### Kiểm tra post có password : post_password_required()
- parameter :