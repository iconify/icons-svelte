<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ag-1enbvw.css';
import '../../css/w/wr232yb7i.css';
import '../../css/f/f7l2tpb5v.css';
import '../../css/r/r0ucq9bxk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ag-1enbvw"/><path class="wr232yb7i"/><path class="f7l2tpb5v"/><path class="r0ucq9bxk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:check-bulk" {...props}></Icon>
