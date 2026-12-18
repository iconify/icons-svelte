<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sk1ldcc7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sk1ldcc7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:multi-cloud" {...props}></Icon>
