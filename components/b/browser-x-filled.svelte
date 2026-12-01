<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/armlh6bop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="armlh6bop"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:browser-x-filled" {...props}></Icon>
