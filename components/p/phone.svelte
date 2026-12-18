<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aw13_6x2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aw13_6x2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone" {...props}></Icon>
