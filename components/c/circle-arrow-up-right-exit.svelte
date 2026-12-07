<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcrzizbxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jcrzizbxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:circle-arrow-up-right-exit" {...props}></Icon>
