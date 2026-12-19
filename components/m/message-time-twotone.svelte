<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/r/r9da3qbvt.css';
import '../../css/f/fm0fkh2co.css';
import '../../css/z/zlbio-b-h.css';
import '../../css/g/gqmipd94t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="r9da3qbvt"/><path class="fm0fkh2co"/><path class="zlbio-b-h"/><path class="gqmipd94t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-time-twotone" {...props}></Icon>
