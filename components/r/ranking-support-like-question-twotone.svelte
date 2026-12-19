<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oivtx-b9j.css';
import '../../css/k/khrau_bum.css';
import '../../css/b/b9b19ub-t.css';
import '../../css/b/bq5gk6b1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oivtx-b9j"/><path class="khrau_bum"/><path class="b9b19ub-t"/><path class="bq5gk6b1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ranking-support-like-question-twotone" {...props}></Icon>
