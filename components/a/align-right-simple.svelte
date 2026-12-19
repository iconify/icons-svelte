<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e0ka9pxvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e0ka9pxvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-right-simple" {...props}></Icon>
