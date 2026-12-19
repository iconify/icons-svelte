<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t7tboqd6s.css';
import '../../css/u/uye8u7vum.css';
import '../../css/b/bcs3a2bhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t7tboqd6s"/><path class="uye8u7vum"/><path class="bcs3a2bhu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:key" {...props}></Icon>
