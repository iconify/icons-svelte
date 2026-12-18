<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m090ocbzv.css';
import '../../css/t/t83-j3b_m.css';
import '../../css/p/phbr5ac3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m090ocbzv"/><path class="t83-j3b_m"/><path class="phbr5ac3j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:align-objects-top" {...props}></Icon>
