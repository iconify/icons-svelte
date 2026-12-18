<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a24yqwbfv.css';
import '../../css/z/zls1_oujj.css';
import '../../css/o/oa73fkz3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="a24yqwbfv"/><circle class="zls1_oujj"/><line x1="12" x2="12" y1="2.75" y2="6.5"/><path class="oa73fkz3d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:spider" {...props}></Icon>
