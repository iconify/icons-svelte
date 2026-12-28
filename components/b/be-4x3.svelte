<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv9qcacyl.css';
import '../../css/t/tgrq921at.css';
import '../../css/w/wuij3bc9t.css';
import '../../css/l/lkt5jbcct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="tgrq921at"/><path class="wuij3bc9t"/><path class="lkt5jbcct"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:be-4x3" {...props}></Icon>
