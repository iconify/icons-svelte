<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ce_vt4bzx.css';
import '../../css/y/ylv8n8b8s.css';
import '../../css/m/me0wbo9yd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ce_vt4bzx"/><path class="ylv8n8b8s"/><path class="me0wbo9yd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ee-1x1" {...props}></Icon>
