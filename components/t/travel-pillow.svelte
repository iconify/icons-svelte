<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/miws7v8zr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="miws7v8zr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:travel-pillow" {...props}></Icon>
