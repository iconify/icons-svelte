<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ly799t41l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ly799t41l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:messages-square-gloss" {...props}></Icon>
