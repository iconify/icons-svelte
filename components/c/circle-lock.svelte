<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igd-wz_zh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="igd-wz_zh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-lock" {...props}></Icon>
