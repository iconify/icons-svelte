<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p1dxnpbmk.css';
import '../../css/y/y6jd_9hdv.css';
import '../../css/u/u9ry8ekqp.css';
import '../../css/s/sp3brcchx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p1dxnpbmk"/><path class="y6jd_9hdv"/><path class="u9ry8ekqp"/><path class="sp3brcchx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-text-2-broken" {...props}></Icon>
