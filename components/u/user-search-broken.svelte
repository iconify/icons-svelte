<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/faq01y-jw.css';
import '../../css/c/ca00cikjs.css';
import '../../css/t/tboei9bqv.css';
import '../../css/w/wqk_u-fqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="faq01y-jw"/><path class="ca00cikjs"/><path class="tboei9bqv"/><path class="wqk_u-fqd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-search-broken" {...props}></Icon>
