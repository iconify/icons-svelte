<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mqtg0zdph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mqtg0zdph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:torus" {...props}></Icon>
