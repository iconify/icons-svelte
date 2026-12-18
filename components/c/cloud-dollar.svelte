<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/ba57e9bwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ba57e9bwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cloud-dollar" {...props}></Icon>
