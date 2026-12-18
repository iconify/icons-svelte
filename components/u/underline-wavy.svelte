<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d1ticvnzh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d1ticvnzh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:underline-wavy" {...props}></Icon>
