Welcome to the atr-categories-manager wiki!

# Usage:

### Write a shortcode in the format:

[atr_cm_tree taxonomy_t="TAXONOMY_NAME" post_type_t=POST_TYPE uncollapse_all=TRUE]

## Examples:

### Display Woocommerce products categories:
[atr_cm_tree taxonomy_t="product_cat" post_type_t=product uncollapse_all=true]

### Display deafult WP categories:
[atr_cm_tree taxonomy_t="category" post_type_t=post uncollapse_all=true]

### Display custom post type (CPT). In this case I show a CPT taxonomy name "businesses_categories" in the post type "businesses" 
[atr_cm_tree taxonomy_t="businesses_categories" post_type_t=businesses uncollapse_all=true]

