<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e5qr_yb1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e5qr_yb1o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:receipt-line" {...props}></Icon>
