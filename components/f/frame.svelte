<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gt38f2q5p.css';
import '../../css/r/rqzj68byi.css';
import '../../css/p/pxyheqb6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gt38f2q5p"/><path class="rqzj68byi"/><path class="pxyheqb6v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:frame" {...props}></Icon>
