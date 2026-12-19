<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftk_-lb5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftk_-lb5k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-arrow-up" {...props}></Icon>
