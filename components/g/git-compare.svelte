<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bl35w1bdu.css';
import '../../css/f/fi0hyab1o.css';
import '../../css/q/q24lysxcm.css';
import '../../css/b/bx8pm4bbn.css';
import '../../css/u/u7r30-beb.css';
import '../../css/e/ecigmhdhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bl35w1bdu"/><path class="fi0hyab1o"/><path class="q24lysxcm"/><path class="bx8pm4bbn"/><path class="u7r30-beb"/><path class="ecigmhdhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:git-compare" {...props}></Icon>
