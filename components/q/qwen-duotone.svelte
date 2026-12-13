<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obgrl1bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obgrl1bnd primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:qwen-duotone" {...props}></Icon>
