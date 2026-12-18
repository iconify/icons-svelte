<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gyr3m6bpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gyr3m6bpp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:search-question" {...props}></Icon>
