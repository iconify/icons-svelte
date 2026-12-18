<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-mmyxb2y.css';
import '../../css/p/ptjc06t-j.css';
import '../../css/l/lsjvy6ogz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-mmyxb2y"/><path class="ptjc06t-j"/><path class="lsjvy6ogz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:folder-lock" {...props}></Icon>
