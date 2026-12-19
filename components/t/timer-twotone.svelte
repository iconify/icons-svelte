<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8rjzy8ws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p8rjzy8ws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-twotone" {...props}></Icon>
