<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfshbqbkd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfshbqbkd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-badge-right" {...props}></Icon>
