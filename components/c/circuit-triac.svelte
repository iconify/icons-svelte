<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iql9a4bjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iql9a4bjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-triac" {...props}></Icon>
