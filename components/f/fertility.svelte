<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nws95h-sm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nws95h-sm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fertility" {...props}></Icon>
