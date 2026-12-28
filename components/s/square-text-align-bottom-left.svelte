<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xl32ztict.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xl32ztict"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-bottom-left" {...props}></Icon>
