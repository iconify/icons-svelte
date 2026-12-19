<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lut5y628a.css';
import '../../css/e/ervjfekub.css';
import '../../css/n/nia64bbvq.css';
import '../../css/h/hewjrdbvy.css';
import '../../css/g/gj5j6cbpo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lut5y628a"/><path class="ervjfekub"/><path class="nia64bbvq"/><path class="hewjrdbvy"/><path class="gj5j6cbpo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-status-2-broken" {...props}></Icon>
