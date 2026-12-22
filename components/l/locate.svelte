<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/v93aebb5f.css';
import '../../css/z/z866mjqpt.css';
import '../../css/o/o21hzcbyr.css';
import '../../css/u/ulyssebwi.css';
import '../../css/o/o9e2nybih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="v93aebb5f"/><path class="z866mjqpt"/><path class="o21hzcbyr"/><path class="ulyssebwi"/><path class="o9e2nybih"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:locate" {...props}></Icon>
