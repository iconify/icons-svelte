<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qtbuhrbbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qtbuhrbbh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:brush-stroke" {...props}></Icon>
