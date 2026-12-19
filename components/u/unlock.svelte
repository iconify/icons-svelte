<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k4k4exb0q.css';
import '../../css/l/ldrzt-b-y.css';
import '../../css/m/m7qezbc5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k4k4exb0q"/><path class="ldrzt-b-y"/><path class="m7qezbc5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:unlock" {...props}></Icon>
