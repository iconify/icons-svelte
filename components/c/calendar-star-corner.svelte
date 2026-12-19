<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e7_xk1b5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e7_xk1b5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-star-corner" {...props}></Icon>
