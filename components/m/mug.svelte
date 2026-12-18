<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dwu68zbrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dwu68zbrh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mug" {...props}></Icon>
