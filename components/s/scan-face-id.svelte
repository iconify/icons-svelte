<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m4_ramb2p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m4_ramb2p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-face-id" {...props}></Icon>
