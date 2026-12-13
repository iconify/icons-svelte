<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwa9qibje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwa9qibje primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:grok-duotone" {...props}></Icon>
