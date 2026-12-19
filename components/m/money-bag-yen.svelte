<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_jqb7yhi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_jqb7yhi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:money-bag-yen" {...props}></Icon>
