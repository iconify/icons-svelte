<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-ip7ozlj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-ip7ozlj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:share-2-outline" {...props}></Icon>
