<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jonmcpipa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jonmcpipa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:combination-lock-solid" {...props}></Icon>
