<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xt2oaobeg.css';
import '../../css/m/mh_4_7b9w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="xt2oaobeg"/><path class="mh_4_7b9w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:oh-my-cpa" {...props}></Icon>
