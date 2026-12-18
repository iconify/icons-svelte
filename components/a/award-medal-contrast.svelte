<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ov4rsvgfq.css';
import '../../css/d/denwo6bnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ov4rsvgfq"/><path class="denwo6bnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:award-medal-contrast" {...props}></Icon>
