<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kaneucc_s.css';
import '../../css/u/ufter-yrf.css';
import '../../css/x/xcja4qb9i.css';
import '../../css/f/filyedt1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kaneucc_s"/><path class="ufter-yrf"/><path class="xcja4qb9i"/><path class="filyedt1a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-right-twotone" {...props}></Icon>
