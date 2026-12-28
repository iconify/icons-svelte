<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xl25btbip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xl25btbip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:hard-hat" {...props}></Icon>
