<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzl4icbbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jzl4icbbh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bookmark" {...props}></Icon>
