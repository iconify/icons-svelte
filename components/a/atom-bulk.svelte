<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/ml_5qrb6k.css';
import '../../css/n/n-n-p6b7h.css';
import '../../css/w/we6_fmb8b.css';
import '../../css/a/ag8b-cw7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ml_5qrb6k"/><path class="n-n-p6b7h"/><path class="we6_fmb8b"/><path class="ag8b-cw7v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:atom-bulk" {...props}></Icon>
