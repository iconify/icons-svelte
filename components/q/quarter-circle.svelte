<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxh4amb8p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxh4amb8p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:quarter-circle" {...props}></Icon>
