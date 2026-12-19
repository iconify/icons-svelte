<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jihhskubo.css';
import '../../css/q/q6rqknbvc.css';
import '../../css/t/tboei9bqv.css';
import '../../css/w/wqk_u-fqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jihhskubo"/><path class="q6rqknbvc"/><path class="tboei9bqv"/><path class="wqk_u-fqd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-search" {...props}></Icon>
