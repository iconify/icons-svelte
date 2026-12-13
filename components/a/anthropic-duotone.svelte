<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cxl6kbohn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cxl6kbohn primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:anthropic-duotone" {...props}></Icon>
