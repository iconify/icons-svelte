<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pynf0m-il.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pynf0m-il"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:triangle-down" {...props}></Icon>
