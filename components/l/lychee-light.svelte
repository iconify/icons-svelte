<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmo9tlb1w.css';
import '../../css/m/mug8bcccv.css';
import '../../css/z/zbrr10b9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="wmo9tlb1w"/><path class="mug8bcccv"/><path class="zbrr10b9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:lychee-light" {...props}></Icon>
