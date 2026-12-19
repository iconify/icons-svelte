<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oi7nl1u8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oi7nl1u8t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-tl" {...props}></Icon>
