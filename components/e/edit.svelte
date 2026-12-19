<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/thqu6wrlm.css';
import '../../css/r/ry3iv-6lf.css';
import '../../css/c/c5k3abslx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="thqu6wrlm"/><path class="ry3iv-6lf"/><path class="c5k3abslx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:edit" {...props}></Icon>
