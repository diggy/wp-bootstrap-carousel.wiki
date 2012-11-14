Welcome to the wp-bootstrap-carousel wiki!

## Shortcode

Display post or page attachments as a Bootstrap Carousel with following shortcode:

[carousel]

## Shortcode Parameters

The shortcode takes following parameters:

### Query Variables

* **post_parent**: (integer) The ID of the post parent. Modify this to display a slideshow of attachments of a post in another post. Default: the ID of the current post.
* **post_status**: (string) The post status of the image attachments. Default: 'inherit'.
* **post_type**: (string) The post type of the image attachments. Default: 'attachment'.
* **post_mime_type**: (string) The mime type of the image attachments. Default: 'image'.
* **exclude**: (array) An array of images to exclude from the slideshow. Behavior of this parameter is likely to change in the near future. Default: the ID of the current post's thumbnail.
* **order**: (string) The order of the attachments. Default: 'ASC'.
* **orderby**: (string) How to order the attachments. Default: 'ID'.

### Javascript Variables

* **interval**: (integer) Rotation speed of the images in the slideshow. Default: 5000.
* **pause**: (string) Default: 'hover'
* **thickbox**: (bool) Whether to open images in a thickbox when clicked. Default: 1

### Display Variables

* **width**: (integer) The width of the container and the images. Default: $content_width if the variable is set, otherwise '100%'.
* **image_size**: (string) The thumbnail size of the images in the carousel. Default: 'large'.
* **rel**: (string) The rel attribute of attachment links. Default: empty.
* **file**:  (bool) Whether to link to the actual attachment file, ot to the attachment page. Default: 1.
* **comments**: 1 (bool) Whether to show comments link (if comments are open). Default: 1.
* **slide**: (bool) Whether to start sliding automatically (currently not available). Default: 1

### Example

[carousel exclude="12,15,19" interval="2000" comments="0"]