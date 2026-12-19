<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c0-ck1bnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c0-ck1bnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-pencil-simple" {...props}></Icon>
