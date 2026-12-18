<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qptcgzbjv.css';
import '../../css/h/hsz4nssqr.css';
import '../../css/i/iq1r4zxkt.css';
import '../../css/x/xre9boxnf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="qptcgzbjv"/><rect class="hsz4nssqr"/><rect class="iq1r4zxkt"/><path class="xre9boxnf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cattail" {...props}></Icon>
