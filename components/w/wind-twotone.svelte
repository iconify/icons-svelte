<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/c/c7ez4obfk.css';
import '../../css/n/nzgxm213i.css';
import '../../css/d/dzijqza1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="c7ez4obfk"/><path class="nzgxm213i"/><path class="dzijqza1o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wind-twotone" {...props}></Icon>
