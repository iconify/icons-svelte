<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bn69gi6rd.css';
import '../../css/f/fh4ut6a5m.css';
import '../../css/f/f_lg2lbcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bn69gi6rd"/><path class="fh4ut6a5m"/><path class="f_lg2lbcd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-add" {...props}></Icon>
