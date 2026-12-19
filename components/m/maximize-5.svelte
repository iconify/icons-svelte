<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k3zfd48ua.css';
import '../../css/o/oi4l7z0so.css';
import '../../css/x/xpa8exb9b.css';
import '../../css/n/n4kvwgnll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k3zfd48ua"/><path class="oi4l7z0so"/><path class="xpa8exb9b"/><path class="n4kvwgnll"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:maximize-5" {...props}></Icon>
