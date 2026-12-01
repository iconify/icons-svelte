<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j1qz2s_0a.css';
import '../../css/b/botv2ubel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":720,"height":720};
const content = `<path class="j1qz2s_0a"/><path class="botv2ubel cls-1"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:whatsapp" {...props}></Icon>
