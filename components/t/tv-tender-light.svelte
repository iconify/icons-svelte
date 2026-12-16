<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z8m63yjul.css';
import '../../css/k/knl94t3wd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="z8m63yjul"/><path class="knl94t3wd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tv-tender-light" {...props}></Icon>
