<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jihhskubo.css';
import '../../css/j/juojrmb8d.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/t/tboei9bqv.css';
import '../../css/w/wqk_u-fqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jihhskubo"/><path class="juojrmb8d"/><g class="n52mgrb1s"><path class="tboei9bqv"/><path class="wqk_u-fqd"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-search-twotone" {...props}></Icon>
