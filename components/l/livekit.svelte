<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-xk-uwnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="o-xk-uwnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:livekit" {...props}></Icon>
