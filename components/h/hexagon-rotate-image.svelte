<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-4-l_agz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-4-l_agz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-rotate-image" {...props}></Icon>
