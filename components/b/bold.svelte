<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nnqu9lbeq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nnqu9lbeq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bold" {...props}></Icon>
