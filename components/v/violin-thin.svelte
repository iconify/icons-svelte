<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dj2sj-b2v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="dj2sj-b2v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:violin-thin" {...props}></Icon>
