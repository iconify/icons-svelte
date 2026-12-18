<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gt0y9vynj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gt0y9vynj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spa" {...props}></Icon>
