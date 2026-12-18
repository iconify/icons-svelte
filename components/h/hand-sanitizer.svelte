<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/utfjfs0bq.css';
import '../../css/k/k5w2_1xfk.css';
import '../../css/b/b15mnbbvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="utfjfs0bq"/><path class="k5w2_1xfk"/><line x1="12" x2="12" y1="7.5" y2="4.25"/><path class="b15mnbbvy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hand-sanitizer" {...props}></Icon>
