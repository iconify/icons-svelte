<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1ayz1bgy.css';
import '../../css/r/rjgc-lbwq.css';
import '../../css/g/g7sc5jbat.css';
import '../../css/w/w1_yb-lpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b1ayz1bgy"/><line x1="4" x2="16" y1="7.5" y2="7.5"/><path class="rjgc-lbwq"/><circle class="g7sc5jbat"/><path class="w1_yb-lpb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:french-press" {...props}></Icon>
