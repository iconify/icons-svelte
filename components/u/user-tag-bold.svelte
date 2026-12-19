<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2id096oe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2id096oe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tag-bold" {...props}></Icon>
