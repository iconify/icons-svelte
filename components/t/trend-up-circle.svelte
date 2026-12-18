<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/k/kgboqa7fa.css';
import '../../css/c/c1o5c3bnd.css';
import '../../css/x/xilobvjvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="kgboqa7fa"/><path class="c1o5c3bnd"/><path class="xilobvjvl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:trend-up-circle" {...props}></Icon>
