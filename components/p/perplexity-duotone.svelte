<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m37hkbhje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m37hkbhje primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:perplexity-duotone" {...props}></Icon>
