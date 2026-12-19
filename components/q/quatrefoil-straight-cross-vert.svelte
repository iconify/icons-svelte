<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vdzc4vy2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vdzc4vy2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:quatrefoil-straight-cross-vert" {...props}></Icon>
