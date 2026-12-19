<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i15lhcbbo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i15lhcbbo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:circuit-junction-solid" {...props}></Icon>
