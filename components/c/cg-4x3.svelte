<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/brqy3ac2d.css';
import '../../css/y/y9omcfbum.css';
import '../../css/n/ns950nbwh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="brqy3ac2d"/><path class="y9omcfbum"/><path class="ns950nbwh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cg-4x3" {...props}></Icon>
