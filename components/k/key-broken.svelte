<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qg8kjydln.css';
import '../../css/u/uye8u7vum.css';
import '../../css/b/bcs3a2bhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qg8kjydln"/><path class="uye8u7vum"/><path class="bcs3a2bhu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:key-broken" {...props}></Icon>
