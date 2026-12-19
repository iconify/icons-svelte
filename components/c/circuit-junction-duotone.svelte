<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-sl_g65l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary w-sl_g65l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:circuit-junction-duotone" {...props}></Icon>
