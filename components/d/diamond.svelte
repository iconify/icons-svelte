<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cm5z4c-5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cm5z4c-5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:diamond" {...props}></Icon>
