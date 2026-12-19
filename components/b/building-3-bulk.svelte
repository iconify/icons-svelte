<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l1_50achg.css';
import '../../css/b/bl82bnbfl.css';
import '../../css/k/kqhyp3bmw.css';
import '../../css/j/jfhgldmgb.css';
import '../../css/e/e1fytibyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l1_50achg"/><path class="bl82bnbfl"/><path class="kqhyp3bmw"/><path class="jfhgldmgb"/><path class="e1fytibyp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:building-3-bulk" {...props}></Icon>
