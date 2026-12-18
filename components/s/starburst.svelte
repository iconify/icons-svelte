<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0ioi9mho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0ioi9mho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:starburst" {...props}></Icon>
