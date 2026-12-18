<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vja9vkbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vja9vkbgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-dislike" {...props}></Icon>
