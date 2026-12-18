<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/arhly_dqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="arhly_dqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:airplane-mode" {...props}></Icon>
