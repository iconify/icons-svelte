<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkc371y5m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zkc371y5m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:mic-2-gloss" {...props}></Icon>
