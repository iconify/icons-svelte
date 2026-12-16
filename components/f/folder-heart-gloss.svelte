<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wj4qozpfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wj4qozpfg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-heart-gloss" {...props}></Icon>
