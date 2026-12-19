<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vvft2ccty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vvft2ccty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-chevron-diverge" {...props}></Icon>
