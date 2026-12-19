<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qr169_4wb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qr169_4wb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:qr-code" {...props}></Icon>
