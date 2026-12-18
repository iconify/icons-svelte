<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdp3hb1le.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdp3hb1le"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:search-settings" {...props}></Icon>
