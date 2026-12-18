<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mey-embvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mey-embvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:badge" {...props}></Icon>
