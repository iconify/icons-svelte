<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wc957-bjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wc957-bjh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:minus" {...props}></Icon>
