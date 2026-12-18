<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e_g6ugbsj.css';
import '../../css/t/t-psczbqj.css';
import '../../css/r/r5in_tbws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e_g6ugbsj"/><path class="t-psczbqj"/><path class="r5in_tbws"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:rainbow" {...props}></Icon>
