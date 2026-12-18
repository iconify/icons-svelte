<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spa2ybb_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<rect class="spa2ybb_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:rectangle-vertical" {...props}></Icon>
