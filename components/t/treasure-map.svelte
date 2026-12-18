<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jtv57obgd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jtv57obgd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:treasure-map" {...props}></Icon>
