<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/th7l4qbfv.css';
import '../../css/f/f1my25bwx.css';
import '../../css/b/biv86gb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="th7l4qbfv"/><path class="f1my25bwx"/><path class="biv86gb5b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:redo-broken" {...props}></Icon>
