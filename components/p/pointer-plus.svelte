<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ef49-zbbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ef49-zbbt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pointer-plus" {...props}></Icon>
