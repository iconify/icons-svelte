<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_0rv6brs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_0rv6brs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:path-dot-to-dot" {...props}></Icon>
