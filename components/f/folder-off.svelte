<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hf1jxbcrt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hf1jxbcrt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:folder-off" {...props}></Icon>
