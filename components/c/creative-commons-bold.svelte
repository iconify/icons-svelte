<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-tgqsvdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-tgqsvdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:creative-commons-bold" {...props}></Icon>
