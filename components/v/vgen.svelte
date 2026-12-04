<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lzmakyblb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lzmakyblb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:vgen" {...props}></Icon>
