<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zln4qwbxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zln4qwbxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:alpha" {...props}></Icon>
