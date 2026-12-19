<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w6-e1vkxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w6-e1vkxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-subtract-back" {...props}></Icon>
