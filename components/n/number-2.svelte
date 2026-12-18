<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uyzwskz7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uyzwskz7w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:number-2" {...props}></Icon>
