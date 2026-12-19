<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/o/o-5sejajk.css';
import '../../css/x/xgbafmufn.css';
import '../../css/w/w9j00dbdb.css';
import '../../css/w/w0eleudel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="o-5sejajk"/><path class="xgbafmufn"/></g><path class="w9j00dbdb"/><path class="w0eleudel"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:size-duotone" {...props}></Icon>
