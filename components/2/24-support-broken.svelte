<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dcygaabxy.css';
import '../../css/l/lijfjnoqe.css';
import '../../css/d/dao-kpzgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dcygaabxy"/><path class="lijfjnoqe"/><path class="dao-kpzgr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:24-support-broken" {...props}></Icon>
