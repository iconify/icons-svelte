<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a0xp51lqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="a0xp51lqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:imba-wordmark" {...props}></Icon>
