<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e83slycgy.css';
import '../../css/d/dxcl0tb7m.css';
import '../../css/i/iufaf7g1w.css';
import '../../css/w/wt4lb2bgs.css';
import '../../css/a/aobv25n5o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="e83slycgy"/><path class="dxcl0tb7m"/><path class="iufaf7g1w"/><path class="wt4lb2bgs"/><path class="aobv25n5o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bv-1x1" {...props}></Icon>
