<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g74m3rybx.css';
import '../../css/z/z4vf1fb_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="g74m3rybx"/><path class="z4vf1fb_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ma-4x3" {...props}></Icon>
