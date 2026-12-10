<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qb2xapbrq.css';
import '../../css/m/ms9gh3b_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="qb2xapbrq"/><path class="ms9gh3b_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:oh-my-cpa-dark" {...props}></Icon>
