<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b-4z7i5cq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b-4z7i5cq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:paperclip-outline" {...props}></Icon>
