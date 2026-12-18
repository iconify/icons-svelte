<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mq9b12ypb.css';
import '../../css/b/bqx8eybot.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mq9b12ypb"/><line x1="14.5" x2="9.5" y1="8" y2="16"/><circle class="bqx8eybot"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coupon-clock" {...props}></Icon>
