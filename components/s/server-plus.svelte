<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/gco_p1nnq.css';
import '../../css/m/mwya3nh-i.css';
import '../../css/k/ko6kz5s8z.css';
import '../../css/b/b1-9sk1na.css';
import '../../css/l/lqsz7pvvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="gco_p1nnq"/><path class="mwya3nh-i"/><path class="ko6kz5s8z"/><path class="b1-9sk1na"/><path class="lqsz7pvvp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:server-plus" {...props}></Icon>
