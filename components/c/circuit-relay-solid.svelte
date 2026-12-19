<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qk5nfrzuf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qk5nfrzuf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:circuit-relay-solid" {...props}></Icon>
