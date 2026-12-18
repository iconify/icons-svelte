<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tc62lccpy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tc62lccpy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:crowbar" {...props}></Icon>
