<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w4zf5juoo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w4zf5juoo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-close-corner" {...props}></Icon>
