<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i9592jbbr.css';
import '../../css/g/ghks1plth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i9592jbbr"/><path class="ghks1plth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-contrast" {...props}></Icon>
