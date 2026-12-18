<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fdth7rb7v.css';
import '../../css/p/pycjkwb9q.css';
import '../../css/z/zyob6jknx.css';
import '../../css/k/k30f9wz4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fdth7rb7v"/><path class="pycjkwb9q"/><path class="zyob6jknx"/><path class="k30f9wz4a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:tent" {...props}></Icon>
