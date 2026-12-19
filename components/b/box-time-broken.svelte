<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s30ep7boz.css';
import '../../css/z/zlwqqkrze.css';
import '../../css/l/lnpjmqpbo.css';
import '../../css/m/mi_xf8bmo.css';
import '../../css/c/clup_ybuv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s30ep7boz"/><path class="zlwqqkrze"/><path class="lnpjmqpbo"/><path class="mi_xf8bmo"/><path class="clup_ybuv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:box-time-broken" {...props}></Icon>
