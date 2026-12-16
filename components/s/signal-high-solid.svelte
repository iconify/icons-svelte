<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mw-5knbce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mw-5knbce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:signal-high-solid" {...props}></Icon>
