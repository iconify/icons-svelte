<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j04yd4f8z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j04yd4f8z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-round" {...props}></Icon>
