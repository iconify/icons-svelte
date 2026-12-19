<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lut5y628a.css';
import '../../css/e/ervjfekub.css';
import '../../css/g/gj5j6cbpo.css';
import '../../css/j/j42-atn4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lut5y628a"/><path class="ervjfekub"/><path class="gj5j6cbpo"/><path class="j42-atn4l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-favorite-2-broken" {...props}></Icon>
