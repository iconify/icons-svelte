<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg5c2jeco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hg5c2jeco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:head-side" {...props}></Icon>
