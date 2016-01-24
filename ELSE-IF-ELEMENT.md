## &lt;elseif&gt;&lt;/elseif&gt;

# Attributes
* condition : if condition

`<if condition="dog_count < cat_count">`

`</if> `

`<elseif condition="cat_count > dog_count">`

`</elseif>`

The above would be compiled as.

`if ( dog_count > cat_count ){`

`}`

**`else if ( cat_count > dog_count ){`**

**`}`**