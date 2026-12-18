<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k--zx2bge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k--zx2bge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:thermometer-minus" {...props}></Icon>
