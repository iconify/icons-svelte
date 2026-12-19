<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/f/fxr1y8xbn.css';
import '../../css/g/gklhx3bqs.css';
import '../../css/q/qwxet2bkz.css';
import '../../css/d/dpgj1bb7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="fxr1y8xbn"/><g class="gklhx3bqs"><path class="qwxet2bkz"/><path class="dpgj1bb7k"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-cross-twotone" {...props}></Icon>
