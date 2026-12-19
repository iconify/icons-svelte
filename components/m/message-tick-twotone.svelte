<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bevdyih-g.css';
import '../../css/e/e13nu0vvi.css';
import '../../css/l/lacmed98p.css';
import '../../css/p/pii-icboy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bevdyih-g"/><path class="e13nu0vvi"/><path class="lacmed98p"/><path class="pii-icboy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-tick-twotone" {...props}></Icon>
