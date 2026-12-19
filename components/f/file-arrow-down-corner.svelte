<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/es047qbyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="es047qbyo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-down-corner" {...props}></Icon>
