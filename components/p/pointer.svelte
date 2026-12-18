<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aw0zt8bck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aw0zt8bck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pointer" {...props}></Icon>
