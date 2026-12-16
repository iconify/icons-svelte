<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/l/l99dz-pzz.css';
import '../../css/g/gt74wnxbp.css';
import '../../css/f/ffau4vb3i.css';
import '../../css/e/eno2_3lri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="l99dz-pzz wm-shadow"/><path class="gt74wnxbp wm-shadow"/><path class="ffau4vb3i"/><path class="eno2_3lri"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:gem" {...props}></Icon>
