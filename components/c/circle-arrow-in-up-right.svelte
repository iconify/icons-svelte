<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mtl1diwsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mtl1diwsi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-up-right" {...props}></Icon>
