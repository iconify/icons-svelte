<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o0e00-b2f.css';
import '../../css/d/d6jc_y31t.css';
import '../../css/c/ce5b6prym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o0e00-b2f"/><path class="d6jc_y31t"/><path class="ce5b6prym"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:danger-twotone" {...props}></Icon>
