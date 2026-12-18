<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lwq7_5r5f.css';
import '../../css/x/xifygebcc.css';
import '../../css/o/ov1z-6bpe.css';
import '../../css/u/uxkzsjbve.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lwq7_5r5f"/><path class="xifygebcc"/><path class="ov1z-6bpe"/><path class="uxkzsjbve"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chess" {...props}></Icon>
