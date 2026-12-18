<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cip2r87bd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cip2r87bd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:badge-x" {...props}></Icon>
