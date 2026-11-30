<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/irrffbcbq.css';
import '../../css/m/mf24v3b9v.css';
import '../../css/l/l0-11rbmr.css';
import '../../css/r/r9ftplb1u.css';
import '../../css/g/g-kmxqb-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="irrffbcbq"/><path class="mf24v3b9v"/><path class="l0-11rbmr"/><path class="r9ftplb1u"/><path class="g-kmxqb-l"/><path class="irrffbcbq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:contact-duotone" {...props}></Icon>
