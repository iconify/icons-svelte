<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yog7bwreq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yog7bwreq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dart" {...props}></Icon>
