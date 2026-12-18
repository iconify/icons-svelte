<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-m1xekit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-m1xekit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:trim" {...props}></Icon>
