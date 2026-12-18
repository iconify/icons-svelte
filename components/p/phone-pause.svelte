<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r2y38ebeb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r2y38ebeb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-pause" {...props}></Icon>
