<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qbbn47boe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qbbn47boe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-uranus" {...props}></Icon>
