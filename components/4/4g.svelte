<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vcdszxbad.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vcdszxbad"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:4g" {...props}></Icon>
