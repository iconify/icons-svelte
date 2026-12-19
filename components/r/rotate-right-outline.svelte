<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bj27bqbdw.css';
import '../../css/m/mv2na1beo.css';
import '../../css/n/nk1i09b1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bj27bqbdw"/><path class="mv2na1beo"/><path class="nk1i09b1o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:rotate-right-outline" {...props}></Icon>
