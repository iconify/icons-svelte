<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gci3rrbxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gci3rrbxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:download-lock" {...props}></Icon>
