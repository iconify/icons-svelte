<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k-4hc0bww.css';
import '../../css/i/ii8-3abvi.css';
import '../../css/u/ujkabkbln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k-4hc0bww"/><path class="ii8-3abvi"/><path class="ujkabkbln"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-question-broken" {...props}></Icon>
