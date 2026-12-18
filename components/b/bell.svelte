<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4p-ssb2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a4p-ssb2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bell" {...props}></Icon>
