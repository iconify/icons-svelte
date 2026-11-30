<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yoz90_bob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yoz90_bob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:planet-pluto" {...props}></Icon>
