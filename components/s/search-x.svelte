<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h75-t0e-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h75-t0e-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:search-x" {...props}></Icon>
