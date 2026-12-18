<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/im3dwcuhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="im3dwcuhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bookmark-search" {...props}></Icon>
