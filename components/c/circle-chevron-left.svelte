<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-uutt3ev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-uutt3ev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-left" {...props}></Icon>
