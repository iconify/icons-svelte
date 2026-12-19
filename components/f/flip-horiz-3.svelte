<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-td_y6ug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-td_y6ug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flip-horiz-3" {...props}></Icon>
