<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e6b0ll64b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e6b0ll64b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lock-x" {...props}></Icon>
