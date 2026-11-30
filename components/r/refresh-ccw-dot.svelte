<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tu1vc7bfc.css';
import '../../css/y/yyswytbkd.css';
import '../../css/b/bqih12bwn.css';
import '../../css/q/qb_upbbvc.css';
import '../../css/c/cxjf4bc6z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tu1vc7bfc"/><path class="yyswytbkd"/><path class="bqih12bwn"/><path class="qb_upbbvc"/><path class="cxjf4bc6z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:refresh-ccw-dot" {...props}></Icon>
