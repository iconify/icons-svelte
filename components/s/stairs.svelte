<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xk7xr2b1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xk7xr2b1e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:stairs" {...props}></Icon>
