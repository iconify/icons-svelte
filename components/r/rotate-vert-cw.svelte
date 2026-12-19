<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qj9qrybbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qj9qrybbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-vert-cw" {...props}></Icon>
